# Ad Click Aggregator and Stream Processing

Design an ad click aggregator: the system behind an ads dashboard such as Google Ads or Meta Ads. When a user clicks an ad on a website or app, the system must count clicks per ad, per minute, per country, and per device. It must show numbers to advertisers within a minute and produce exact counts for billing.

## Lambda Architecture

We use a Lambda architecture: data is processed along two paths in parallel. One path is fast but approximate; the other is slower but exact.

## Clarifying Questions

- **Do we count clicks, impressions, or both?** Clicks only. Impressions use the same design at 100 times the volume. An impression means an ad was shown to a user (the ad loaded on the page); the user may not have noticed or interacted with it.
- **How fresh should dashboards be?** Within about one minute.
- **How exact must the numbers be?** Dashboard counts should be close (within 0.1%); billing counts must be exact.
- **How can advertisers slice the data?** By ad, campaign, country, device, and time (minute to day).
- **How many clicks are expected?** 1 billion per day, with a peak rate 5 times the average.
- **Must the user wait for counting?** No. The redirect should complete in under 100 ms.
- **Can the same click arrive more than once?** Yes (double-clicks, retries, or replays), so deduplication is needed.
- **How long is data retained?** Kafka: 7 days; S3: forever.

## Functional Requirements

- Redirect the user to the advertiser's page when they click an ad, and record the click.
- Count clicks per ad, with breakdowns by country and device.
- Let advertisers query clicks for an ad or campaign over a time range at minute or day granularity.
- Show the most-clicked ads from the last hour.
- Ignore duplicate and clearly invalid clicks (forged URLs, bots), and count invalid clicks separately.
- Produce exact click counts for billing.
- Recompute any past period from raw data.

## Non-Functional Requirements

- Redirect latency: p99 under 100 ms.
- Click durability: no acknowledged click is lost.
- Dashboard freshness: less than one minute behind real time.
- Dashboard accuracy: within 0.1%.
- Billing accuracy: exact.
- Click-path availability: 99.99%.
- Query latency: p99 under 1 second for interactive dashboards.
- Recoverability: any period can be recounted from raw data.

## Back-of-the-Envelope Estimates

| Item | Calculation | Result |
|---|---|---|
| Click rate | 1 billion clicks/day | 11.6k/s average; 60k/s at peak |
| Event size | `click_id`, IDs, IP, user agent, timestamp | ~200 bytes |
| Ingest bandwidth | 60k/s × 200 bytes | ~12 MB/s at peak |
| Raw data per day | 1 billion × 200 bytes | ~200 GB/day |
| Kafka storage | 200 GB × 7 days × 3 replicas | ~4 TB |
| S3 storage | ~40 GB/day × 365 days | ~15 TB/year |
| Aggregate rows | ~50M (ad, country, device, minute) rows/day × 40 bytes | ~2 GB/day; under 1 TB/year |

## API Design

```text
GET /click?ad=77&imp=9f2c...&exp=1766800000&sig=a81f...
    -> 302 Location: https://advertiser.com/landing?utm=...

GET /v1/ads/{adId}/stats?from=&to=&granularity=minute|hour|day&groupBy=country,device
    -> { series: [ { window, clicks, invalid }, ... ] }

GET /v1/campaigns/{campaignId}/stats?...    (same shape)
GET /v1/ads/top?window=1h&n=100             -> [ { adId, clicks } ]

Internal event (Kafka topic ad.clicks):
{ clickId, adId, campaignId, userId, ip, userAgent, country, device, ts, sigOk }
```

> **In plain words:** The click URL carries a signature. When the Ad Server shows an ad, it creates a unique impression ID (`imp`), an expiry time, and an HMAC signature of the values using a secret key. A bot cannot invent a valid click URL, and the same impression ID can only count once. The `clickId` is this impression ID.

The click endpoint is a **GET with a redirect** because it is a plain link the browser follows. Stats endpoints are read-only and can be cached for a few seconds.

## Initial Simplest Design

![Initial ad click service and SQL design](image.png)

## Deep Dives

### 1. Click Aggregation, Validation, and Redirect

![Click service validation, Kafka publishing, and S3 archive flow](image-1.png)

**Step 6:** Kafka Connect sinks copy all events from Kafka to S3 as Parquet files, partitioned by time. This is the permanent raw record.

#### Kafka Partitions: 64

**Why 64?**

- **Peak write load:** 60k events/s × 200 bytes = 12 MB/s. One partition handles about 10 MB/s of writes, so two partitions would be enough for bandwidth.
- **Consumer work:** Each Flink task handles deduplication, state, and windowing at roughly 2k–5k events/s. At peak, 60k / 5k = about 12 tasks.
- **Headroom:** Traffic may grow by 3–5 times, and we want spare capacity: 12 × 5 = 60, rounded up to 64.

The S3 path looks like this:

```text
s3://clicks/raw/dt=yyyy-mm-dd/hour=HH/
```

#### Parquet Files

Parquet stores data column by column: all click IDs together, all ad IDs together, and all country values together.

| Field | Value 1 | Value 2 | Value 3 |
|---|---|---|---|
| `click_id` | `c1` | `c2` | `c3` |
| `ad_id` | `77` | `77` | `12` |
| `country` | `IN` | `US` | `IN` |

When the Ad Server shows an ad, it stamps the click link with a tamper-proof seal so we can later verify that the link is real and unchanged.

The signature consists of:

- `adId`
- `imp`: the impression ID, a random UUID the Ad Server creates for one showing of an ad to one user.
- `exp`: the expiry time; after this time, the link is no longer valid.
- A secret key known only to our server.
- `HMAC(secret, ad|imp|exp)`: a function that combines the secret with the text (for example, `8812f4c...|17920400`) and produces a fixed-size scrambled string: the signature.
- `sig`: the result. The `|` character separates the fields.

Example link:

```text
https://click.auraads.com/click?ad=77&imp=12398f-332-...&exp=178903000&sig=fdsa9834adf...
```

When a user clicks:

1. The click service receives the link.
2. It takes `ad`, `imp`, and `exp` from the link and computes the HMAC using the same secret.
3. It compares the result with the `sig` in the link:
   - If they match, the link is genuine.
   - If they differ, the link is fake and is rejected.
4. It checks that `exp` is still in the future.

### 2. Stream Aggregation, Windows, and Watermarks

![Flink stream aggregation, deduplication, and ClickHouse upsert flow](image-3.png)

- A Flink job reads the `ad.clicks` topic, with one task per partition (64 in parallel).
- A keyed state remembers click IDs seen in the last hour; a second event with the same ID is dropped.
- Clicks are grouped by `(ad ID, country, device)` into tumbling one-minute windows by event time and counted.
- When the watermark passes a window's end, the window total is emitted to the sink.
- Events that arrive after the allowed lateness go to the side topic `ad.clicks.late`.
- The job writes a checkpoint to S3 every 40 seconds.

State is stored in RocksDB on each task. Checkpoints are stored in S3. Results are stored in ClickHouse in `clicks_1m`.

#### Where the State Lives: RocksDB

“State” is the notebook each task keeps while it works: which click IDs it has seen and the running count for each open window. RocksDB is a small database on the task's machine that holds this notebook on local SSD. This lets the notebook be larger than memory and survive a restart of the task process.

**Why RocksDB?** It is an embedded key-value store built on an LSM tree. Writes go to a memtable and are flushed to SST files on disk. This is the same idea as the memtable and SSTable in a distributed key-value store.

#### How an Event Is Judged Late

1. Every Flink task keeps a watermark: the newest event time it has seen minus 30 seconds. It only moves forward.
2. A new event arrives. Flink looks at its event time (the timestamp the click service put in the event) and works out which window it belongs to—for example, 12:00 to 12:01.
3. It checks: is `watermark >= window end + allowed lateness`? Here, allowed lateness is 2 minutes, so the 12:00–12:01 window is fully closed once the watermark passes 12:03:00.
4. If not, the event is added to that window. If the window has already fired, its total is recomputed and upserted again.
5. If yes, the window's state has already been deleted from RocksDB. The event cannot be counted here, so it is pushed to a second Kafka topic.

This is what the state in RocksDB looks like:

**Table 1: Seen click IDs (deduplication state)**

| Key (bytes, shown readably) | Value |
|---|---|
| `[kg17] 09f93f9-dfadf03-...` | Seen, last touched 12:00:10 |
| `[kg17] 08df-3rdsf-...` | Seen, last touched 12:00:14 |
| `[kg42] 0fds8f-3rdsf-...` | Seen, last touched 12:00:20 |

`kg` is the key group: a bucket number Flink puts in front of every key in the state.

**TTL:** 1 hour.

**Table 2: Window counters**

| Key | Value |
|---|---|
| `[kg 17] (ad 77, IN, mobile), window 12:00 to 12:01` | Count = 3 |
| `[kg 17] (ad 77, IN, mobile), window 12:01 to 12:02` | Count = 1 |
| `[kg 17] (ad 77, US, desktop), window 12:00 to 12:01` | Count = 2 |
| `[kg 17] (ad 77, IN, mobile), window 12:00 to 12:01` | Count = 4 |

**TTL:** A timer.

Each device gets a different impression ID, which becomes the `click_id`.

This is what an S3 checkpoint looks like:

```text
s3://flink/checkpoints/job077/
|
|_chk-1234
|   - metadata
|
|_chk_1235
|   - metadata
|
|_shared
|   |_7f03.....0041.sst
|   |_203.....0042.sst
|   |_4f03.....0043.sst
|   |_7603.....0044.sst
```

Metadata contains:

- An index file (a few KB), checkpoint ID `1234`, and timestamp `12:00:00`.
- For each task, which SST files hold its state.
- Kafka offsets (for example, partition 5 → 8,100,000).

`_shared` contains the actual SST files.

### Windows, Watermarks, and Late Data

![One-minute windows, watermarks, and late-arriving clicks](image-4.png)

### 3. Exactly-Once Processing, Duplicates, and Fraud

There are four layers of protection against duplicates:

1. The click service retries producing to Kafka; the Kafka idempotent producer (`enable.idempotence=true`) lets the broker drop a repeated send.
2. For user double-clicks, refreshes, or URL replays within an hour, Flink deduplicates by click ID using state with a 1-hour TTL.
3. If Flink crashes and replays from the last checkpoint, the sink writes window totals with an upsert key; rewriting gives the same values.
4. For duplicates older than 1 hour or when state is lost, a nightly Spark job deduplicates by `click_id` over the full day.

![Duplicate handling and recovery layers](image-5.png)

### 4. Hot Keys and Skews

![Salting hot ad keys and combining partial counts](image-6.png)

**How do we know which ads are hot?** A background job counts clicks per ad per minute and publishes ads above a certain threshold—say, 2,000 clicks/s—to the config. All other ads use salt count 1 (no split).

### 5. Reconciliation, Late Data, and Billing

![Batch recount from S3 raw clicks for exact billing counts](image-7.png)

The `ad.clicks.late` topic is not used here.

### 6. Serving Queries Fast

- The Dashboard API picks the table from the requested granularity: the last 2 hours use `clicks_1m`, the last 7 days use `clicks_1h`, and longer ranges use `clicks_1d`.
- It checks Redis for `stats:{adId}:{from}:{to}:{granularity}`. A cache hit returns immediately.
- On a cache miss, it queries ClickHouse. The table is sorted by `ad_id, window_start`, so one ad's range is read contiguously.
- The result is stored in Redis with a 60-second TTL.

**Top ads from the last hour:** A job runs every minute, sums clicks by ad, and writes the top 100 to the Redis sorted set `top:click:1h`. The API reads the sorted set.

## Data Model and Schema

```mermaid
%%{init: {"theme": "dark", "flowchart": {"wrappingWidth": 420, "nodeSpacing": 70, "rankSpacing": 90}}}%%
flowchart LR
    Title["Data model: events, aggregates, raw archive, metadata, and state"]

    Kafka["**Kafka topic: ad.clicks**<br/>Key: click_id<br/><br/>click_id (UUID, from the impression)<br/>ad_id, campaign_id, advertiser_id<br/>user_id or cookie, IP, user_agent<br/>ts (server time = event time)<br/>country, device<br/>sig_ok (token valid?)"]

    ClickHouse["**ClickHouse: clicks_1m** (ReplacingMergeTree)<br/>Key: ad_id, country, device, window_start<br/><br/>clicks (UInt64)<br/>invalid_clicks (UInt64)<br/>version (higher wins on merge)<br/><br/>ORDER BY (ad_id, window_start)"]

    Rollups["**Roll-ups (materialized views)**<br/>clicks_1h, clicks_1d<br/>Summed from clicks_1m<br/><br/>**clicks_final** (exact, from Spark)<br/>Same columns, written by the batch job"]

    S3["**S3 raw clicks (Parquet)**<br/>s3://clicks/raw/dt=2026-12-27/hour=10/<br/>part-0001.parquet (all events, including invalid ones; never edited)"]

    SQL["**SQL (PostgreSQL)**<br/>ads(ad_id, campaign_id, advertiser_id, url)<br/>campaigns(campaign_id, daily_budget, status)<br/><br/>Small; read by the Ad Server and Dashboard API"]

    Redis["**Redis (cache)**<br/>stats:{adId}:{from}:{to} → JSON, TTL 60 s<br/>topads:1h (ZSET: ad_id, clicks)<br/>Rebuilt every minute"]

    Flink["**Flink state (RocksDB, checkpointed to S3 every 30 s)**<br/>seen click_ids: key click_id → true, TTL 1 hour (deduplication)<br/>window counters: key (ad_id, country, device, minute) → count (kept until watermark + 2 min allowed lateness)<br/>Kafka offsets for every partition (in the checkpoint)"]

    Title --- Kafka
    Title --- ClickHouse
    Title --- Rollups

    Kafka --- S3
    ClickHouse --- SQL
    Rollups --- Redis

    S3 --- Flink
    SQL --- Flink
    Redis --- Flink

    style Title fill:none,stroke:none
```

## Final Design

![Final ad click aggregation architecture with streaming dashboards and batch billing](image-8.png)
