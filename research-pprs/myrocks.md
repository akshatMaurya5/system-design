# MyRocks: LSM-Tree Storage Engine for Facebook’s Social Graph — Crisp Writeup

> **Paper:** *MyRocks: LSM-Tree Database Storage Engine Serving Facebook’s Social Graph*
> **Authors:** Yoshinori Matsunobu, Siying Dong, Herman Lee (Facebook)
> **Venue:** PVLDB 13(12), 2020
> **One-liner:** Facebook replaced InnoDB with a RocksDB-backed MySQL storage engine in UDB, cutting instance size by **62.3%**, bytes written by **~75%**, and CPU per workload — without changing MySQL’s upper layers or client apps.

---

## 1. TL;DR — Key Numbers

| Metric (UDB replica set) | InnoDB | MyRocks | Change |
|---|---:|---:|---:|
| Instance size | 2187.4 GB | 824.4 GB | **−62.3%** |
| CPU sec/s (writes only) | 0.89 | 0.55 | **−38%** |
| CPU sec/s (reads + writes) | 1.83 | 1.65 | **−10%** |
| Bytes written / sec | 13.34 MB | 3.42 MB | **−75%** |
| DB servers in UDB | baseline | **< 50%** | **> 2× density** |

Migration completed **August 2017**. Result: less than half the database servers for the same social-graph workload.

---

## 2. The Problem: InnoDB on Flash Hit a Wall

Hardware shifted from HDD → Flash. The bottleneck moved from **IOPS** to **storage capacity**.

```mermaid
flowchart LR
    A[HDD era<br/>Bottleneck: IOPS] --> B[Flash era<br/>Bottleneck: Capacity & Write Amplification]
    B --> C[InnoDB problems on flash]
    C --> C1[Index fragmentation<br/>25–30% block waste]
    C --> C2[Compression inefficiency<br/>16KB page aligned to 4/8KB]
    C --> C3[Per-row txn overhead<br/>~13 bytes/row]
    C --> C4[High write amplification<br/>small update = full 8KB page + doublewrite]
```

### Why B-Tree/InnoDB struggles here

| Issue | InnoDB behavior | Consequence |
|---|---|---|
| Fragmentation | Random writes re-fragment defragmented pages | Constant defrag needed; wears flash |
| Compression | `key_block_size` 4/8 KB alignment | 16 KB→5 KB still occupies 8 KB |
| Row overhead | 6-byte txn ID + 7-byte roll pointer | ~13 B/row |
| Write path | In-place page update | Full page write + doublewrite |

**Goal:** ≥50% space reduction vs compressed InnoDB, **without regressing CPU/I/O**.

---

## 3. The Solution: MyRocks = MySQL + RocksDB

MyRocks is a MySQL **pluggable storage engine** built on **RocksDB** (LSM-tree key-value library). Upper layers stay untouched.

```mermaid
flowchart TB
    subgraph MySQL["MySQL Server (unchanged)"]
        C[MySQL Clients]
        S[Server Layer<br/>Parser · Optimizer · Replication · SQL]
        P[Pluggable Storage Engine Interface]
        C --> S --> P
    end
    P --> I[InnoDB Engine<br/>B+Tree]
    P --> M[MyRocks Engine]
    M --> R[RocksDB<br/>LSM-tree embedded library]
```

**Why this architecture matters:**
- No client application changes.
- Same SQL, replication, backups, failover tooling.
- MyRocks and InnoDB replicas can replicate from each other → easy migration.

---

## 4. RocksDB / LSM Internals (in one diagram)

```mermaid
flowchart TB
    W[Write] --> WAL[WAL]
    W --> MT[MemTable<br/>in-memory sorted buffer]
    MT -->|flush when full| L0[Level 0<br/>SST files]
    L0 -->|compaction| L1[Level 1]
    L1 -->|compaction| L2[Level 2]
    L2 -->|compaction| L3[Level 3]
    L3 -->|compaction| LMAX[Level max<br/>~90% of data]
    style LMAX fill:#ffe0b2
```

- Writes go to **MemTable + WAL**.
- MemTable flushes to **immutable SST files**.
- SSTs are organized into **levels of exponentially increasing size**.
- **Compaction** merges overlapping SSTs; removes stale data.
- **Bloom filters** per SST skip unnecessary reads.

### B-Tree vs LSM: write path

```mermaid
flowchart LR
    subgraph BT[B-Tree / InnoDB]
        B1[Update row] --> B2[Find page] --> B3[Modify full 8KB page] --> B4[Write page + doublewrite]
    end
    subgraph LS[LSM / RocksDB]
        L1[Update row] --> L2[Append to MemTable/WAL] --> L3[Batch flush to SST] --> L4[Compaction merges]
    end
```

LSM avoids in-place updates → **lower write amplification**, **better compression**, **no fragmentation**.

---

## 5. Key Engineering Optimizations

### 5.1 Read-path optimizations

| Optimization | Problem solved | Mechanism |
|---|---|---|
| **Mem-comparable keys** | LSM does many more key comparisons | Encode MySQL keys bytewise-comparable |
| **Reverse key comparator** | Reverse/descending scans slow in LSM | Store association secondary keys in inverse byte order → descending scan = forward scan (~15% gain) |
| **Prefix bloom filter** | Range scans touch many sorted runs | 20-byte prefix (index ID + `id1` + `assoc_type`) skips runs without prefix |
| **Faster approximate size** | Cost estimation expensive | Skip when index hint given; estimate via full SSTs first; combine min/max lookup |

**Prefix bloom filter intuition:**

```mermaid
flowchart LR
    Q["Range scan WHERE id1=X AND assoc_type=Y"] --> P{Prefix<br/>Bloom Filter}
    P -->|maybe contains| R1[Read SST run]
    P -->|definitely not| R2[Skip SST run]
```

### 5.2 Tombstone optimizations

Problem: secondary-index updates generate Delete + Put. Tombstones accumulate and slow range scans.

```mermaid
flowchart TB
    subgraph Before[Before]
        B1[Put k=1,v=1] --> B2[Put k=1,v=2] --> B3[Delete k=1]
        B3 --> B4[Tombstone persists until Lmax<br/>Range scans scan tombstones]
    end
    subgraph After[After: SingleDelete + DTC]
        A1[SingleDelete k=1] --> A2[Tombstone dropped when<br/>matched Put removed]
        A2 --> A3[Deletion Triggered Compaction<br/>compacts tombstone-dense ranges early]
    end
```

| Feature | What it does |
|---|---|
| **SingleDelete** | Tombstone removable once matched Put is gone. Safe because MyRocks never does multiple Puts to same secondary key without SingleDelete. |
| **DTC (Deletion Triggered Compaction)** | Detects tombstone-dense key ranges and triggers compaction early. |
| **Periodic Compaction** | Forces old Delete/Put to reach Lmax so stale data is physically reclaimed. |

Paper’s LinkBench result: DTC + SingleDelete gave the **most stable QPS** under sustained deletes/updates.

### 5.3 Space & compaction optimizations

| Optimization | Purpose |
|---|---|
| **Skip bloom filter at Lmax** | Lmax holds ~90% of data → bloom DRAM reduced ~90% |
| **Rate-limited compaction & file deletion** | Prevent compaction I/O and SSD trim spikes from stalling user queries |
| **Bulk loading (RocksDB file ingestion)** | Bypass MemTable/compaction; direct SST ingest into Lmax |
| **Hybrid compression** | Zstandard for Lmax; LZ4 for upper levels. ~80% of compaction bytes are non-Lmax; compaction time → ~1/3 |
| **Direct I/O** | Slab memory −80%+, less kernel page-cache dependence |

**Bulk loading throughput (paper Figure 6, qualitative):**

```
Rows/s
  ▲
  │                                   MyRocks + bulk load  ●
  │                             ●
  │                       ●
  │                 ●
  │           ●
  │     ●
  │  ○        ○        ○        ○     MyRocks w/o bulk load
  │ ●        ●        ●        ●      InnoDB
  └──────────────────────────────────► Tables loaded in parallel
       1        5       10       20
```

Reported: **2.2× (1 table) to 5.7× (20 tables)** higher load throughput vs InnoDB.

### 5.4 Extra benefits

- **Online backup / long snapshots**: MyRocks holds a row-version reference; InnoDB may rewind a long UNDO chain.
- **REPLACE / blind INSERT**: can skip random reads — but Facebook **disabled** in UDB due to replication/trigger consistency risks.
- **Checkpoint cloning**: SSTs are immutable → hard-link checkpoint, easy physical clone.

---

## 6. Migration: How They Did It Safely

### 6.1 Validation tools

```mermaid
flowchart LR
    subgraph Prod[Production]
        MP[MySQL Prod<br/>Audit Plugin] --> Q[Captured queries]
    end
    Q --> MS[MyShadow<br/>replay queries]
    MS --> TD[Test MyRocks instance]
    MS --> Repo[(Query repository)]

    subgraph DC[Data Correctness Tool]
        S1[Single mode<br/>PK vs SK consistency]
        S2[Pair mode<br/>full-scan checksums across engines]
        S3[Select mode<br/>compare captured SELECT results]
    end
```

| Tool | Mode | What it catches |
|---|---|---|
| **MyShadow** | Replay | Query regressions, CPU/I/O differences, crashes |
| **Data Correctness** | Single | PK/SK inconsistency inside one instance |
| | Pair | Missing/extra rows vs InnoDB |
| | Select | Result mismatches on real queries |

Real bugs found: RocksDB compaction Delete/SingleDelete bugs; prefix bloom filter returning too few rows.

### 6.2 Migration topology

```mermaid
flowchart TB
    subgraph P1[Phase 1: Pre-migration]
        A[Primary InnoDB] --> A1[5 InnoDB replicas]
    end
    subgraph P2[Phase 2: Serve reads]
        B[Primary InnoDB] --> B1[3 InnoDB replicas]
        B --> B2[2 MyRocks replicas<br/>logical + physical copy]
    end
    subgraph P3[Phase 3: Serve writes]
        C[Primary MyRocks] --> C1[3 InnoDB replicas]
        C --> C2[3 MyRocks replicas]
    end
    subgraph P4[Phase 4: Complete]
        D[Primary MyRocks] --> D1[MyRocks replicas only]
    end
    P1 --> P2 --> P3 --> P4
```

Key safety rule: **always keep ≥2 instances of each engine in a replica set** during transition, so losing instances never forces an expensive logical migration.

### 6.3 Transactional semantics — the sharp edge

| Aspect | InnoDB | MyRocks |
|---|---|---|
| Repeatable Read model | Snapshot + **gap locks**; locking reads ≈ Read Committed | **Snapshot Isolation** (PostgreSQL-style) |
| Gap locks | Yes | No |
| Conflicting rows | Often block/serialize | Can return **conflict errors** |
| Binlog requirement | Statement-based needs gap locks | Row-based avoids need |
| Observed migration issue | — | **Visibly more errors** under Repeatable Read; some apps depended on gap locks |

**Mitigation:** talk to app owners, switch safe workloads to **Read Committed**, log gap-lock-dependent queries.

---

## 7. Results Summary

```mermaid
flowchart LR
    subgraph Wins[MyRocks wins]
        W1[62.3% smaller instances]
        W2[75% fewer bytes written]
        W3[~38% less CPU for writes]
        W4[~10% less CPU reads+writes]
        W5[2.2–5.7× faster bulk load]
        W6[Stable range scans with DTC+SingleDelete]
    end
    subgraph Costs[Costs / risks]
        C1[More key comparisons]
        C2[Bloom filters consume DRAM]
        C3[Tombstone tuning]
        C4[Compaction stalls / trim spikes]
        C5[Snapshot Isolation ≠ InnoDB RR]
        C6[Many tunables]
    end
```

Read latency in UDB was **comparable** to InnoDB. Write CPU and bytes written improved substantially.

The same success led Facebook to migrate **Messenger from HBase to MySQL/MyRocks**.

---

## 8. Pros & Cons

### ✅ Pros

- **Space**: no B-tree fragmentation, finer compression, low per-row overhead, stale data reclaimed.
- **Write efficiency**: lower write amplification, ~75% fewer bytes written.
- **Secondary indexes**: no random reads for maintenance.
- **Bulk loading**: huge operational win for migrations and new tables.
- **MySQL compatibility**: same SQL, replication, tooling; mixed-engine replica sets.
- **Compression flexibility**: per-level algorithms.
- **Snapshots/backups**: efficient long consistent reads and checkpoint clones.
- **Open-source contribution**: transactional support, bulk loading, prefix bloom filters added to RocksDB.

### ⚠️ Cons

- **Read amplification**: multiple sorted runs, extra seeks for short ranges, slow backward scans.
- **CPU sensitivity to key comparisons**.
- **DRAM for bloom filters**; skipping Lmax bloom saves memory but hurts empty lookups.
- **Tombstones** slow range scans; requires SingleDelete + DTC + tuning.
- **Compaction stalls**; burst writes can outpace flush/compaction.
- **SSD trim spikes** from mass SST deletion.
- **Memory allocator/kernel sensitivity**: jemalloc, buffered vs direct I/O.
- **Not for read-heavy, fully in-memory workloads** — paper explicitly excludes these.
- **Many tunables**, workload-dependent; operational outliers need monitoring.

---

## 9. Transactional Performance: Boost or Issue?

| Workload type | Expected effect |
|---|---|
| Write-heavy, non-conflicting | **Boost** — lower CPU/bytes written, faster secondary-index maintenance |
| Read + write mixed (UDB-like) | **Slight boost** — ~10% less CPU, comparable latency |
| Conflict-heavy under Repeatable Read | **Issue** — Snapshot Isolation surfaces conflicts as errors where InnoDB gap locks serialized |
| Apps relying on gap locks | **Issue** — semantic change; needs Read Committed or redesign |
| Long-running consistent reads | **Boost** — version reference vs UNDO chain rewind |
| Blind inserts / REPLACE | Potential boost, but **risky** with triggers/replication; Facebook disabled |

**Bottom line:** MyRocks is a **write-and-space optimization**, not a universal InnoDB drop-in. Its transactional model differs materially: Snapshot Isolation vs InnoDB’s Repeatable Read + gap locks. Validate with shadow traffic and correctness checks before promoting to primary.

---

## 10. Lessons Learned (paper’s Section 6)

1. **Understand the full stack** — flash, Linux kernel, allocators — not just the DB.
2. **Don’t ignore outliers** — many production issues appeared on one or a few instances; p90/p99 would miss them.
3. **SQL compatibility is a migration superpower** — MyShadow and correctness tools worked on both engines.
4. **LSM has more knobs** — more workload-dependent and harder to tune than InnoDB.
5. **Beware memory stalls** — page-cache allocation stalls and kernel slab overhead led to Direct I/O.
6. **Correctness checks must continue after deployment** — they found real bugs post-launch.

---

## 11. Final Verdict

```mermaid
flowchart TB
    Q{Is your workload<br/>flash-capacity-bound,<br/>write-heavy,<br/>many secondary indexes?}
    Q -->|Yes| Y[MyRocks is a strong candidate<br/>Validate txn semantics first]
    Q -->|No| N{Read-heavy and<br/>fits in RAM?}
    N -->|Yes| N1[Stay on InnoDB<br/>space savings minimal]
    N -->|No| N2[Benchmark both<br/>Check gap-lock / RR dependencies]
```

**Use MyRocks when:** space, write amplification, bulk loading, and MySQL compatibility matter, and you can tune compaction/bloom filters and handle Snapshot Isolation semantics.

**Avoid or be cautious when:** the workload is read-intensive and memory-resident, relies on InnoDB Repeatable Read/gap locks, is conflict-heavy, or has many reverse range scans.

> **The paper’s real contribution is not “LSM beats B-tree.”** It is a production-proven playbook for **replacing a storage engine underneath a live SQL system** — with the validation tooling, incremental replica topology, and workload-specific optimizations needed to make that migration safe at Facebook scale.
