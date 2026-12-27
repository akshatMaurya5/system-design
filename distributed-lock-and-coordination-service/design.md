# Distributed Lock and Coordination Service

Design a distributed lock and coordination service like ZooKeeper or etcd. Many machines run the same application, and sometimes exactly one of them must do a job—for example, act as the leader or run a nightly cleanup that writes to a shared file. They need a small, always-correct place to agree on questions such as who holds lock X, who is the leader, and what the current configuration is.

The main rule is that two machines must never believe they hold the same lock. Systems such as Kafka and HBase use ZooKeeper, and etcd provides similar coordination. These services are core building blocks.

## Introduction

- **Agreement by majority (consensus):** The service is a small cluster of 3 or 5 nodes, with one leader. A change is accepted only after a majority of nodes has saved it to disk. If one machine dies, no acknowledged data is lost and the cluster cannot create two different truths. The protocol is called Raft.
- **A lock is a key with a lease:** A lease is a timer, for example, 10 seconds. The client must keep renewing it. If the client dies, renewals stop, the lease expires, the key is deleted, and the lock is free. Nobody is stuck forever.
- **Fencing token:** A paused client may wake up later and still think it holds the lock. Each lock grant therefore carries an increasing number. The protected resource rejects any number older than the newest one it has seen.

## Scale

- **Clients:** 50k services and 100k watchers
- **Data:** Small, under 8 GB; values under 1 MB

## Functional Requirements

- Put, get, and delete small keys. Keys are grouped by prefix, like folders (for example, `/locks/job-42`).
- Atomic compare-and-set: “Create this key only if it does not exist.”
- Leases: create a lease with a TTL, attach keys to it, renew it, and delete the keys when it expires.
- Watches: subscribe to a key or prefix and receive every change in order, resuming from a given revision after a disconnect.
- Locks: `lock(name)` and `unlock(name)` with a fencing token.
- Leader election: campaign and resign for a named election.
- Every key has revision history so clients can read old values and watch from the past.

## Non-Functional Requirements

| Requirement | Target | Why |
|---|---|---|
| Consistency | Linearizable writes and reads | Two holders of one lock is the failure we must prevent. |
| Availability | Survives failures of a minority (1 of 3, 2 of 5) | CP: below a majority, the cluster is unavailable. |
| Durability | An acknowledged write is on disk on a majority | Lock state must survive crashes and restarts. |
| Write latency | About 5–20 ms in one region | One `fsync` on the leader and a round trip to followers. |
| Failover time | New leader in 1–3 s | Election timeout is a few heartbeats. |
| Throughput | About 10k writes/s, 100k+ reads/s | One leader orders all writes. This is not meant for bulk writes. |
| Lock release on death | Within the lease TTL, about 10 s | Trade-off: a shorter TTL means faster recovery but more false expirations. |

## What Is Stored

| Use | Key | Value |
|---|---|---|
| Lock | `/lock/job-42/lease77` | Empty or the owner's name |
| Leader election | `/election/payments/lease12` | `10.0.0.5:8000` (the leader's address) |
| Service discovery | `/services/search/10.0.0.7` | `{port: 9000, zone: a}` |
| Configuration | `/config/db/max_connections` | `200` |
| Feature flag | `/flags/new-checkout` | `on` |

## Back-of-the-Envelope Estimation

| Item | Calculation | Result |
|---|---|---|
| Keepalives | 50k clients × 1 keepalive every 3 s | ~17k/s, handled in leader memory and not written to disk |
| Lock traffic | 5k lock-and-unlock operations/s × 2 writes | ~10k writes/s at peak |
| Watch events | ~10k writes/s × ~10 watchers per key | ~100k events/s, spread over all nodes |
| Data size | 1M × 1 KB | ~1 GB, fitting in memory and on one disk |
| Write latency | Leader `fsync` (2 ms) + follower round trip + follower `fsync` (2 ms) | ~5–10 ms in one region |
| Cluster size | 3 nodes tolerate 1 failure; 5 tolerate 2; 7 tolerate 3 | 5 nodes is the usual choice |

The real bottleneck is not storage; it is the single leader. Every write goes through its disk and network, and adding more nodes makes writes slower, not faster. So we keep the data tiny and put heavy read and watch load on followers.

## API Design

```text
Put(key, value, leaseId?)                    -> { revision }
Get(key | prefix, revision?, serializable?)  -> { kvs[], revision }
Delete(key | prefix)                         -> { revision }
Txn(compare[], onSuccess[], onFailure[])     -> atomic "if ... then ... else ..."
    e.g. if createRevision(/locks/job-42/A) == 0 then Put(...)

LeaseGrant(ttlSeconds)   -> { leaseId }
LeaseKeepAlive(leaseId)  (stream; renews the timer)
LeaseRevoke(leaseId)     (deletes all attached keys)

Watch(key | prefix, startRevision)
    -> stream of events { type, key, value, revision }

High-level helpers (client library, built on the calls above):
Lock(name) -> { ownerKey, fencingToken }    Unlock(ownerKey)
Campaign(election, value) / Resign(...)     Observe(election)
```

> **In plain words:** Only a handful of primitives exist: put/get, a conditional transaction, a lease timer, and a watch. Locks and leader election are recipes built from these in the client library. This keeps the server small and easy to make correct.

Every response carries the cluster **revision**. Writes are idempotent when expressed as a transaction with a comparison (for example, “create only if it does not exist”), so a retry cannot take the lock twice.

## Initial Design

![Initial design: workers request locks from a lock server, which replicates to a backup server.](image.png)

## Deep Dives

### 1. Consensus and Replication (Raft)

Think of a class with a teacher who is the leader. The teacher writes each new rule on the board only after a majority of students have written it in their notebooks. If the teacher leaves, any student who has all the rules written down can take over, so nothing agreed upon is forgotten.

![Raft write replication: a client sends a transaction to the leader, which persists the log entry and replicates it to followers before committing.](image-1.png)

Meaning of index 12, term 7:

- **Index 12:**
  - Position in the log.
  - The log is a numbered list of changes: entries 1, 2, 3, …, 12.
  - Index 12 means “this is the 12th change ever recorded.”
  - Every node must have the same entry at the same index.
- **Term 7:** Which leader created the entry.

Example log:

| Index | 10 | 11 | 12 |
|---|---|---|---|
| Term | 6 | 7 | 7 |
| Entry | `PUT a=1` | `PUT b=2` | `PUT /locks/job-42/A` |

Entry 10 was written by the leader of term 6, so term 7 began afterward.

### 2. Leader Election and Safety

The leader crashes. How do the others pick a new one without ever having two leaders?

- Followers expect a heartbeat from the leader every 100 ms.
- If a follower hears nothing for a random 1–2 s, it stands for election.
- It needs a majority of votes, and each node votes once per term, so two leaders in the same term are impossible.

![Raft leader election: after leader A crashes, node B becomes a candidate in term 8 and wins votes from a majority; the voting rules prevent two leaders in one term.](image-2.png)

### 3. Leases, Sessions, and Keepalives

How does a service know a client is dead, and how does it free the client's lock?

A lease is a rental with a timer. The client has to keep paying—that is, keepalive messages renew the lease. If the client stops, the lease expires and its attached keys are deleted. We never ask whether the client is dead; we only wait for the timer to run out.

1. **Grant:** The client sends `LeaseGrant(ttl=10)`. The leader writes a “grant lease 77” entry through Raft and returns the ID.
2. **Attach:** Every key the client writes (the lock key) carries `lease=77`.
3. **Keepalive:** Every ~3 s (TTL/3), the client sends `KeepAlive(77)` to the leader. The leader resets the expiry in memory. This is not a Raft write, so 17k keepalives per second cost no disk.
4. **Expiry:** If no keepalive arrives within 10 seconds, the leader proposes “revoke lease 77” through Raft. When committed, all keys attached to lease 77 are deleted and watchers receive delete events.

The lease table (TTL and attached keys) is rebuilt from the Raft log on every node. The countdown timers exist only in the leader's memory. Keys are stored in the key-value store with a `lease_id` field.

Here, the client is an application or worker outside the ZooKeeper cluster. It wants a lock. If worker A dies while holding the lock, the lock must free itself.

1. **Grant:** Worker A asks for a 10-second lease. The leader writes lease 77, with a TTL of 10 seconds, to the Raft log. A majority of nodes saves it, so they all know lease 77 exists. Worker A gets back the ID 77.
2. **Attach:** Worker A creates `/locks/job-42/lease77` and attaches it to lease 77. When the lease expires, the key is deleted.
3. **Keepalive:** Every 3 seconds, worker A sends a keepalive for lease 77, resetting its timer to 10 seconds. This changes only a value in the leader's memory. Nothing is written to the log, so this is cheap.
4. **Crash and expiry:** Worker A crashes and stops sending keepalives. After 10 seconds, the timer for lease 77 reaches zero. The leader writes “revoke lease 77” to the Raft log. This is a real write because every node must delete the key. Once a majority has saved it, every node deletes `/locks/job-42/lease77`. Worker B, which was watching the keys, receives a delete event and can take the lock.

### 4. Building a Lock from Keys

Everyone who wants a lock takes a number ticket, which is the revision of their key. The lowest ticket holds the lock. Everyone else watches the person immediately ahead of them in line, and when that person leaves, they check whether they are now first.

![Lock queue: workers create leased lock keys ordered by revision; each waiting worker watches the key immediately before its own.](image-3.png)

1. Create a key and attach a lease.
2. List the `/locks/job-42/` prefix, sorted by revision.
3. If your key has the lowest revision, you hold the lock. Otherwise, watch the key immediately before yours.
4. When that key is deleted (by unlock or lease expiration), list the prefix again; you may now be first.

Watching only the key before yours avoids waking all 1,000 waiting writers when the holder releases the lock. Instead, exactly one waiting client wakes.

5. **Unlock:** Delete your key (or revoke the lease). The next client in line is woken.
