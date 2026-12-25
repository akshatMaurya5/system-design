# Distributed Key-Value Store

## Functional requirements

- `put(key, value)` stores a value.
- `get(key)` returns a value.
- `delete(key)` removes a value.
- Data is distributed across many nodes and survives node failures.
- Callers can choose the consistency level for each request.
- Replicas repair themselves.

## Non-functional requirements

- Availability: 99.99+%.
- Latency: p99 under 10 ms; median about 2 ms.
- An acknowledged write survives one node failure.
- Consistency is eventual by default and tunable per request.
- Nodes can be added or removed while requests are being served.

## Back-of-the-envelope estimates

- Data: 100B keys x 1 KB = 100 TB (cannot fit on one machine).
- With three replicas: 100 TB x 3 = 300 TB on disk.
- Nodes: 300 TB / 2 TB usable per node, with 2x headroom: about 300 nodes.
- Replica work:
  - Writes: 200k x 3 = 600k/s.
  - Reads: 800k x 2 = 1.6M/s.
  - About 2k writes/s and 5k reads/s per node.
- Bloom filter memory: 1B keys per node [300B copies / 300 nodes] x 10 bits, or about 1.25 GB per node.
- Memtable flush: 2k writes/s x 1 KB = 2 MB/s. At a 64 MB flush size, a new SSTable is created about every 30 seconds per node.
- Adding a node with consistent hashing moves about 1/300 of the data, or about 1 TB [0.33% of the keys].

## API design

### Client API

| Call | Purpose | Result |
| --- | --- | --- |
| `put(key, value, consistency, context?)` | Store a value. `context` is the version previously read, so the store knows what the client is updating. | `OK` and the new version |
| `get(key, consistency)` | Read a value. | The value and its context; if there is a conflict, return several values |
| `delete(key, consistency)` | Delete a value by writing a tombstone. | `OK` |

### Consistency levels

For `N = 3` replicas:

| Level | Replicas that must answer | Use |
| --- | --- | --- |
| `ONE` | 1 | Caches and sessions: prefer speed over accuracy |
| `QUORUM` | 2 (a majority) | Default; reads can see the latest acknowledged write when the read and write quorums overlap |
| `ALL` | 3 | Strongest; fails if any replica is down |
| `LOCAL_QUORUM` | A majority of replicas in the local data center | Multi-data-center setup; avoids slow cross-region waits |

### Node-to-node API

| Call | Purpose |
| --- | --- |
| `replicaWrite(key, value, version)` | The coordinator asks a replica to store a value. |
| `replicaRead(key)` | The coordinator asks a replica for its version. |
| `hint(key, value, targetNode)` | Keep a write for a node that is down. |
| `gossip(stateDigest)` | Exchange information such as live nodes and tokens with a random peer. |
| `merkleRoot(range)`, `syncRange(range)` | Compare and repair data ranges. |
| `stream(range)` | Move data to a node that has joined. |

Anti-entropy is a background job that finds and fixes differences between replicas. A Merkle root is the hash summarizing the data in a key range on one node. For example, it may be a short hash such as `9a3f`, built from all keys and values in that range. Comparing roots shows whether the replicas match; if they do not, the nodes compare smaller ranges to locate the differences.

## Initial design

![Initial design: a client sends put and get requests to a router, which selects one of three nodes using hash(key) mod 3.](image.png)

Adding a fourth node changes `(hash(key) mod 4)` for about 75% of keys, so most of the data would need to move.

## Deep dives

### 1. Partitioning with consistent hashing

Place the nodes on a circle and hash each key to a point on the same circle. A key belongs to the first node clockwise from its point. When a node is added, it takes over a small arc, so only a small part of the data moves.

The ring information is stored in RAM on every node as a table of tokens and their owners, learned through gossip. Each node stores the data for its token ranges in local SSTables. There is no central ring service.

![Consistent-hashing ring showing key placement, three replicas, and limited data movement when node G joins.](image-1.png)

With only a few nodes, the load can be uneven. For example, with six randomly placed points on a circle, one node might own three times as much data as another. If that node fails, its load falls on a single neighbor. Virtual nodes address both problems.

- **What is a virtual node?** A token is a point on the ring. A physical machine owns many tokens, for example, 256 points spread randomly around the circle.
- **What does it do?** Multiple small slices even out the load. If a machine fails, its slices are passed to many neighbors. A new machine takes small slices from many machines, allowing data to stream in parallel. A stronger machine can be assigned more tokens.
- **What does it cost?** More ring bookkeeping: each node tracks about 300 x 256 tokens, and repair and streaming touch many ranges.

![Virtual nodes: physical machines own multiple small token ranges distributed around the ring.](image-3.png)

Adding a node works as follows:

1. The new node chooses its tokens and contacts a seed node.
2. Gossip spreads the new node's membership and tokens to the other nodes.
3. For each token range, the previous owner streams the data to the new node. Reads continue through the previous owner during streaming.
4. When streaming is complete, the new node marks the ranges ready and starts serving them.
5. The previous owner deletes its old copy later as a cleanup task.

### 2. Replication and quorum (N, W, R)

The coordinator sends each write to all three replicas but waits for `W` acknowledgments. A read asks replicas for their values and waits for `R` responses. If `R + W > N`, the read and write replica sets overlap. Comparing versions in that overlap lets the read find the newest acknowledged value.

Each replica stores its own copy in its commit log, memtable, and SSTables. Replicas do not share storage. Version information, such as a timestamp or vector clock, is stored with each value.

- `N`: number of replicas.
- `W`: write quorum; the number of replicas that must confirm a write before the client receives `OK`.
- `R`: read quorum; the number of replicas that must answer before the value is returned.

![Replication quorum write flow: the coordinator sends a write to three replicas and returns after W=2 acknowledgments.](image-5.png)

For `N = 3`:

- `W = 2`: The coordinator sends the write to all three replicas. As soon as two confirm that they saved it, the coordinator replies `OK` to the client without waiting for the third.
- `R = 2`: The coordinator asks the replicas for their values. As soon as two answer, it compares their versions and returns the newer value without waiting for the third.

![Write and read sequence diagrams showing a coordinator sending writes to replicas and returning the newer version from a read.](image-4.png)

#### Read path

![Read path: the coordinator waits for R=2 replica responses, selects the newer version, and repairs a stale replica in the background.](image-6.png)

### 3. Failures, gossip, and hinted handoff

Gossip lets nodes learn that a node is down. Writes intended for a down replica can be accepted by the next healthy node on the ring and stored as hints. When the down node returns, the hints are handed over, like a neighbor holding a parcel while someone is away.

Hints are stored on disk on the node standing in for the down node, under a path such as `hints/{targetNode}/...`. When delivered, the data is written to the returning node's commit log and SSTables.

#### How a node is declared down: gossip

- Each node has a heartbeat counter that increases every second.
- Nodes periodically choose random peers and exchange what they know. For example, one peer might report heartbeat counters for nodes F and G.
- Each side keeps the highest counter it has seen for each node.
- If a node's counter has not advanced for a while, it is suspected to be down. Real systems use a `phi accrual` failure detector, which adapts its suspicion level to network jitter.
- The verdict spreads through gossip. In about 10 rounds (10 seconds), every node knows. No central health monitor is needed.

A phi accrual failure detector turns the time since the last heartbeat into a suspicion score. It compares the delay with the heartbeat intervals observed for that peer. The less likely the delay, the higher the score; once it passes a threshold, the peer is marked down.

![Hinted handoff: a temporary node stores writes for a down replica and transfers them when it recovers.](image-7.png)

Gossip is node-to-node communication with no coordinator involved. Every node runs its own gossip routine and keeps its own view of which nodes are up.

A coordinator can also be a replica. If it is one of the replicas for a key, it handles the request and reads or writes its own local copy while coordinating with the other replicas. If it is not a replica for that key, it forwards the request to the replica nodes and stores nothing for that key.

For example:

- If node A is part of the replica set `A, B, C`, it coordinates the request and reads or writes its local copy.
- If node A is not part of the replica set (for example, the replicas are `D, E, F`), it forwards the request to those nodes and stores no copy of that key.

Each node keeps a view like this:

| Node | Heartbeat counter | Status | Tokens | Last heard |
| --- | ---: | --- | --- | --- |
| A | 5021 (own) | UP | 0..10 | itself |
| B | 5943 | UP | 11..20 | 10:00:01 |
| C | 5923 | UP | 21..30 | 09:50:01 (has not advanced in a while) |

Every second, node A:

1. Increments its own heartbeat counter.
2. Picks one to three random peers, preferring live nodes but sometimes trying one it believes is down.
3. Exchanges a three-message handshake with a peer, such as D:
   - **SYN (A to D):** "Here is a short list of what I know: B is at 4980, C is at 2923..."
   - **ACK (D to A):** "I have newer information about C: 4150, and information about E. I need newer information about B."
   - **ACK2 (A to D):** The full details D requested.
4. Both sides keep the highest counter they have seen for each node and copy over new status, token, or load information.

The digest is a short summary exchanged first, so nodes send only information that is new.

#### How each node notices a failure locally

- Node A checks node C's row. If C's heartbeat has not advanced for longer than usual, A's phi accrual detector raises its suspicion score for C.
- When the score passes a threshold, A marks C as `DOWN` in its own table.
- There is no central coordinator and no vote. Other nodes reach the same conclusion from their own gossip or learn the status when they gossip with A.
- A coordinator checks its local table when choosing nodes for a request.

### 4. Conflicts and versioning

Sometimes the system cannot determine which write is newer because neither write saw the other. The system needs a label that distinguishes "this write is newer" from "these writes happened independently." A `vector clock` provides that label. When writes are independent, the store keeps both and lets the application merge them. The alternative, last-write-wins (LWW), picks one by timestamp and silently drops the other.

Each stored value carries its version, either a timestamp (LWW) or a vector clock. The version is stored in the commit log, memtable, and SSTable record. A `get` returns the version as context, and the client sends it back on the next `put`.

![Vector-clock example showing two concurrent shopping-cart edits and a client merging them into a new version.](image-8.png)

- The cart is the value stored under the key, for example, `[book, pen]`.
- `D1`, `D2`, and `D3` are names for successive versions of the value. `D2` is the cart after `D1`.
- Clock `[A,2]` means node A handled two updates to the cart.

After `D2`, two versions are created from the same parent:

```text
                  D2 [A,2] [book, pen]
                   /                  \
D3 [A,3] [book, pen, cap]       D4 [A,2][B,1] [book, pen, phone]
```

The system compares versions using their clocks:

- `D2` vs. `D3`: `[A,3]` is at least as high as `[A,2]` for every node, so `D3` is a direct successor of `D2` and replaces it.
- `D3` vs. `D4`: `D3` has `A = 3`, while `D4` has `A = 2` and `B = 1`. Neither clock includes the other, so the writes happened independently (concurrently). This is a conflict.

The store does not pick one version and delete the other. When someone calls `get(cart)`, it returns both `D3` and `D4` (called siblings) with their clocks. The application can merge them; for a shopping cart, a sensible merge is the union of the items: `[book, pen, cap, phone]`. The application writes this as `D5` with a clock covering both parents, `[A,4][B,1]`. `D5` is newer than both `D3` and `D4`, so the conflict is resolved.

### 5. Storage engine (LSM trees)

The storage engine does not change files in place. Each write is appended to a log and inserted into an in-memory sorted table. When the table is full, it is saved as a new, immutable sorted file. Reads check memory first and then the files. A background process merges small files into larger ones and removes obsolete data. Sequential writes are fast, while reads may need to check multiple files.

Storage:

- **Disk:** Commit log (`CommitLog-*.log`) and SSTables (`sstable-*Data.db`, `-Index.db`, and `-Filter.db`).
- **RAM:** Memtable and bloom filter.

![LSM storage engine paths: writes go through the commit log and memtable to SSTables; reads use memory, bloom filters, and indexes, while compaction merges files.](image-9.png)

Example memtable:

| Key | Value | Timestamp | Tombstone |
| --- | --- | ---: | --- |
| `user08` | `52` | `329847239479` | `false` |
| `user09` | `343` | `230432234324` | `false` |
| `user21` | empty | `2384632498` | `true` (deleted) |

The memtable is sorted by key, so it is already sorted when flushed to a file.

Example commit log segment at `commitLog/CommitLog-1786500.log`:

| Offset | Sequence | Operation | Key | Value | Timestamp | Checksum |
| ---: | ---: | --- | --- | --- | ---: | --- |
| 0 | 1 | `PUT` | `a` | `5` | `177777` | `ca8f` |
| 91 | 2 | `DELETE` | `b` | tombstone | `17879080` | `cdsaf9` |

The commit log file is binary, not text.

An SSTable consists of files such as:

- `data/sstable-008-Data.db`: records sorted by key.
- `data/sstable-008-Index.db`: keys mapped to byte offsets in `Data.db`.
- `data/sstable-008-Filter.db`: bloom filter.

Example `Data.db` blocks (about 64 KB, compressed with a checksum):

```text
Block 1:
  user8  {name: Asha}  ts 1780980  live
  user81 {name: Ben}   ts 1780930  live
  user18 (deleted)     ts 1780980  TOMBSTONE
Block 2:
  ...
```

The index stores the first key of each block and its offset in `Data.db`, sorted by key:

| First key in block | Offset in `Data.db` |
| --- | ---: |
| `user07` | 0 |
| `user23` | 7689 |
| `user82` | 8900 |

To find `user82`, perform a binary search in the index.

### 6. Keeping replicas in sync (read repair and anti-entropy)

Copies can drift apart over time. Comparing every key on two nodes would mean reading terabytes. Instead, each replica builds a Merkle tree of hashes. If the roots match, the data is identical. If they do not, the replicas compare the two halves, then smaller ranges, until they find the differences. This is like comparing two long books by checking page-group checksums first.

Merkle trees are built in RAM from disk data, one tree per token range per replica. Repaired data goes through the normal commit log, memtable, and SSTable path. The tree can optionally be cached on disk between runs.

![Merkle trees on two replicas identify differing ranges by comparing root and child hashes.](image-10.png)

| Mechanism | Trigger | What it fixes | Cost |
| --- | --- | --- | --- |
| Hinted handoff | A write occurs while a replica is down | Short outages (minutes to hours) | Very cheap; only the missed writes |
| Read repair | A read sees different versions | Frequently read hot keys | Cheap; performed in the background of the read |
| Anti-entropy with Merkle trees | A schedule, for example weekly per range | Long outages, rarely read keys, lost hints, and silent corruption | Heavier; builds trees by scanning data. Run it throttled, one range at a time. |

## Data model and on-disk layout

There is no SQL schema. The store knows keys and values. Each record is stored with its version, and each node keeps its own files and tables on disk and in RAM.

All of this data is local to each node. The ring is kept in RAM and saved in small system tables, `system/peers` and `system/local`.

![Per-node RAM and disk layout, including ring membership, memtable, bloom filters, commit log, SSTables, hints, and system tables.](image-12.png)

![Record format and on-disk layout showing versions, commit log entries, memtable contents, SSTable files, hints, and membership tables.](image-13.png)

![Reference tables showing which data structures serve each request and where key lookups and recovery use them.](image-14.png)

## Scaling and operations

![Scaling and operations table covering capacity, uneven load, hot keys, compaction, tombstones, multiple data centers, and maintenance.](image-16.png)

## Failure scenarios

![Failure-scenario table showing client impact, system recovery behavior, and why acknowledged data remains safe.](image-17.png)

## Final design

![Final design: clients send requests to a coordinator, which uses ring membership, local storage, peer replicas, hint storage, and repair mechanisms.](image-18.png)

## Supporting key expiration

![Key-expiry design showing absolute expiration timestamps, read and compaction behavior, replica repair, optimizations, and trade-offs.](image-19.png)
