# Distributed Job Scheduler

Design a distributed job scheduler like cron as a service or the engine behind Airflow or Quartz.

## Clarifying Questions

- What kinds of schedules? One-time jobs that run at a specified time and recurring jobs.
- What does a job do? Call an HTTPS endpoint or run a small task, up to about one hour.
- How exact must the start time be? Within a few seconds, with p99 under five seconds.
- Can a job run twice? Can it be skipped? Never skipped, rarely twice, and jobs must be idempotent.
- Scale? 500 million jobs defined, 100 million executions per day, and a peak of 20 thousand per second.
- Multi-tenant? Yes, one tenant must not starve.
- What if a job fails? Retry with backoff up to N times, then send it to the dead-letter queue (DLQ) and stop.

## Functional Requirements

- Create a job.
- Pause, resume, update, and delete a job.
- Run each due job on a worker at the scheduled time.
- Retry failed executions with backoff and then send them to the DLQ.
- See a job's execution history and current status.
- Recurring jobs keep producing executions. Define what happens when runs were missed (catch-up policy) or a previous run is still going (overlap policy).
- Apply per-tenant limits so one tenant cannot use up all workers.

## Non-Functional Requirements

- No lost job.
- At-least-once delivery, with an idempotency key and fencing.
  - A fencing token is a number that only grows.
- No double scheduling.
- Start delay: p99 under five seconds.
- Throughput: 20 thousand executions per second at peak.
- Availability: 99.99% for scheduling.
- Durability: Job definitions and executions must survive any single-machine failure.
- Fairness: A single tenant cannot take more than its quota of workers.

## Back-of-the-envelope Estimation

| Item | Calculation | Result |
| --- | --- | --- |
| Jobs defined | Assumption | 500 million, mostly recurring |
| Executions | 100 million per day / 86,400 | Approximately 1.2 thousand per second average |
| Peak rate | Top of the minute or hour is about 15 times the average | Approximately 20 thousand per second |
| Concurrent tasks | 20 thousand per second x 2-second average run | Approximately 40 thousand at peak |
| Workers | 40 thousand / 100 slots each, mostly waiting on HTTP | Approximately 400; 600 with headroom |
| Database writes per execution | Insert execution + claim + complete; heartbeats are rare for short tasks | 3 |
| Database writes at peak | 20 thousand x 3 | Approximately 60 thousand per second, so about 12 database shards at 5 thousand per second each (64 logical shards on approximately 16 nodes) |
| Executions storage | 100 million x approximately 300 B | Approximately 30 GB per day, approximately 900 GB for 30 days hot |
| Jobs storage | 500 million x approximately 1 KB | Approximately 500 GB, sharded |
| Kafka | 20 thousand per second x approximately 100 B | Approximately 2 MB/s, tiny; 32 partitions |
| Poll capacity | 64 shards x 1 poll/s x 1,000 rows | 64 thousand due jobs per second |

**The real bottleneck is not the queue or storage size. It is finding due jobs fast (an index on time per shard), the database write rate (claim and complete for every execution), and the burst at the top of the minute.**

## API Design

```text
- Public (through load balancer + API gateway)
POST   /v1/jobs        { name, schedule: { type: "cron", expr: "0 9 * * *", tz: "Asia/Kolkata" }
                                        | { type: "once", runAt: "2026-12-30T10:30:00Z" },
                         target: { type: "http", url, method, headers }, payload,
                         timeoutSeconds, retry: { maxAttempts: 5, backoffSeconds: 10 },
                         priority: "normal", catchUp: "run_once", overlap: "skip",
                         idempotencyKey }                         -> { jobId }
GET    /v1/jobs/{jobId}
PATCH  /v1/jobs/{jobId}                  { status: "PAUSED" | "ACTIVE", schedule, target }
DELETE /v1/jobs/{jobId}
POST   /v1/jobs/{jobId}/run-now
GET    /v1/jobs/{jobId}/executions?limit=50
POST   /v1/executions/{executionId}/cancel

- Internal (workers, through the internal load balancer to the Execution Service)
POST /internal/executions/{id}/claim     { workerId }            -> { attempt, payload, leaseUntil }
POST /internal/executions/{id}/heartbeat { attempt }             -> { cancelRequested? }
POST /internal/executions/{id}/complete  { attempt, status, error }
```

> **In plain words.** The `idempotencyKey` on job creation protects against a client retrying a network call and ending up with two jobs. The `attempt` number on every internal call protects against a slow old worker overwriting a newer worker's result.

A job calls its target with the headers `Idempotency-Key: <executionId>` and `X-Attempt: 2`, so the target can recognize a repeat.

## Initial Design

![Initial distributed job scheduler architecture](image.png)

## Deep Dives

### 1: Find Due Jobs and Create Executions

![Scheduler polling due jobs and creating executions](image-1.png)

### 2: Dispatch, Claim, Run, and Complete

- A task is in the queue. How does exactly one worker get it, run it, and report back without trusting the queue?

![Worker dispatch, claim, execution, and completion flow](image-2.png)

Customer service means: customers own the service that the job is meant to call.

### 3: A Worker Dies Mid-Task

![Worker failure and execution requeue flow](image-3.png)

### 4: Retries, Timeouts, and Dead Letters

- The worker applies the job's `timeoutSeconds` to the HTTP call. A timeout counts as a failure.
- Check whether the error is retryable. HTTP 5XX, HTTP 429, and timeouts are retryable. HTTP 4XX are not, so the task goes straight to the dead letter queue.
- If the error is retryable and the attempt is less than `maxAttempts`, set `RETRY_WAIT` and `retry_at = now + backoff`, where `backoff = min(cap, base x 2^(attempt-1)) x random(0.5 to 1.5)`.
- The scheduler retry sweeper finds `status = RETRY_WAIT` and `retry_at <= now()`, sets `QUEUED`, and publishes again.
- After the last attempt, push the execution to the DLQ.

### 5: Recurring Jobs, Time Zones, and Missed Runs

| Topic | Rule |
| --- | --- |
| Computing the next run | `next_run_at = cron_next(expr, tz, after = scheduled_for)`, stored in UTC. A cron library does the math. |
| Why from `scheduled_for`? | No drift, and a delayed run does not shift later runs. |
| Time zones | Store the zone name (`Asia/Kolkata`), not an offset, so daylight saving is handled by the zone database. |
| Daylight saving, spring forward (02:30 does not exist) | Run at the next valid time (03:00). |
| Daylight saving, fall back (01:30 happens twice) | Run once, at the first occurrence. |
| Missed runs (scheduler was down) | The job has a `catchUp` policy: `skip` (just schedule the next future run), `run_once` (one catch-up run now, default), or `run_all` (every missed slot, bounded by a limit). |
| Previous run still going when the next is due | `overlap` policy: `skip` (default for reports), `allow`, or `queue` (wait). |
| Update or pause a job | Pause: the Scheduler skips jobs with status `PAUSED`. Update schedule: the Job Service recomputes `next_run_at` and bumps `version` so a poll with the old value cannot overwrite it. |
| Delete a job with queued executions | Mark the job `DELETED`. Workers check the job status when claiming and mark the execution `CANCELLED`. |

> **Stored in:** SQL `jobs`: `cron_expr`, `timezone`, `next_run_at` (UTC), `catch_up`, `overlap`, `version`.

### 6: Scheduler High Availability and Shared Ownership

![Scheduler shard ownership with etcd leases](image-4.png)

Why etcd?

- etcd is built for leases with strong consistency. A database row lease also works at a small scale.

### 7: Bursts, Priorities, and Fairness

A million jobs are all due at 09:00:00, one customer submitted 10 million, and some jobs are urgent. What happens?

> **In plain words.** A theme park gate at opening time: everyone arrives together. We do not turn the gate into a wall. We add more turnstiles (more polls and workers), let VIPs use a fast lane (priorities), and make sure one huge tour group cannot fill the park (tenant quotas).

| Problem | Handling |
| --- | --- |
| The 09:00:00 burst | Polls return up to 1,000 per shard per second (64 thousand per second in total), so a million jobs are created in about 16 seconds. The queue absorbs the rest. Jobs may opt in to `jitterSeconds` to spread themselves. Autoscale workers on Kafka consumer lag. |
| Priorities | Three Kafka topics: `tasks.ready.high`, `tasks.ready.normal`, and `tasks.ready.low`. Workers read them in weighted order (for example 6:3:1), so low priority still progresses but urgent work wins. |
| One tenant floods the system | Per-tenant concurrency quota. Before publishing, the dispatcher checks `quota:{tenant}:{second}` in Redis (token bucket). Over quota: the execution stays `QUEUED` with `published_at` empty and is retried the next second. |
| Noisy target slows all workers | Per-target concurrency limit (for example 50 at a time) so one slow endpoint cannot hold every slot. |
| Hot shard | If one shard has many jobs due in the same second, split by a finer shard key or add more pollers per shard (partition the shard's rows by `job_id mod 4`). |
| Slow poll query | Keep the index tight, keep old finished jobs out of the index (status filter), and archive old executions. |

> **Stored in:** Redis `quota:{tenant}:{second}` (token bucket counters), Kafka priority topics, SQL `jobs.priority`, `jobs.jitter_seconds`.

## Data Model and Schema

Make this diagram look good, widen each block and all.

```mermaid
flowchart TB
    Title["Data model: jobs and executions in SQL, tasks in Kafka, shard leases in etcd"]

    Jobs["**SQL (PostgreSQL) jobs (shard = hash(job_id) mod 64)**<br/>- job_id PK, tenant_id, name<br/>- schedule: type (once | cron), cron_expr, timezone, run_at<br/>- target: HTTP url | topic, payload, timeout_s, priority (high | normal | low)<br/>- retry: max_attempts, backoff_base_s<br/>- status (ACTIVE | PAUSED | DELETED), next_run_at (UTC), version<br/>INDEX (shard, status, next_run_at)"]

    Executions["**SQL (PostgreSQL) executions**<br/>- execution_id PK, job_id, scheduled_for<br/>- status: QUEUED | RUNNING | SUCCEEDED | RETRY_WAIT | DEAD | CANCELLED<br/>- attempt, worker_id, lease_until, retry_at, published_at<br/>- started_at, finished_at, error, result_ref<br/>UNIQUE (job_id, scheduled_for)<br/>INDEX (status, lease_until) INDEX (status, retry_at)"]

    Kafka["**Kafka**<br/>tasks.ready.high / .normal / .low key = job_id value = { execution_id, job_id, attempt }<br/>tasks.dead value = { execution_id, error }<br/>(messages are only pointers. The row in SQL is the truth)"]

    Etcd["**etcd**<br/>/sched/shard/{0..63} = scheduler instance id (lease 10 s)<br/>Schedulers also keep per-tenant rate counters in Redis:<br/>quota:{tenant}:{second} = running count"]

    S3["**S3 (long-term)**<br/>executions older than 30 days are moved from SQL to Parquet files: s3://jobs/executions/dt=2026-12-01/part-0001.parquet<br/>SQL keeps only recent executions, so the hot tables stay small."]

    Title --- Jobs
    Title --- Executions

    Jobs --- Kafka
    Executions --- Etcd

    Kafka --- S3
    Etcd --- S3

    style Title fill:none,stroke:none
```

## Final Design

![Final distributed job scheduler architecture](image-5.png)
