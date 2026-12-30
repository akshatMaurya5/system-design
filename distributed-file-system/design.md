# Distributed File System

Design a distributed file system in the style of the Google File System, Hadoop HDFS, and the storage layer under Amazon S3.

## Clarifying Questions

- What kind of files? Mostly large (100 MB to several TB): logs, videos, and data sets. Some files are small.
- Do files change? No. Write once, read many times, and replace whole objects.
- How is it accessed? S3-style REST for most users and a native client for big data jobs.
- How durable? Never lose data (11 nines).
- Consistency: After a successful PUT, any GET or LIST sees it (read-after-write).
- Scale: 100 PB usable, about 2 billion objects, and 2 TB/s read throughput.
- Hardware: Thousands of commodity servers.
- Deletes and costs? Deletes are soft for a few days. Cold data should be cheaper.

## Functional Requirements

- Create buckets and folders.
- Download a whole file or a byte range of it.
- List files by prefix or folder. Get file information: size, time, and checksum.
- Rename and delete files. Deleted files can be recovered for a few days.
- Control access: owner, per-user, and per-bucket permissions.

## Non-Functional Requirements

- Durability: 11 nines.
- Availability: 99.99% for reads and writes.
- Consistency: Strong read-after-write for new objects. Files are immutable after close.
- Throughput: About 2 TB/s aggregate.
- Latency: First byte under 100 ms for reads.
- Scalability: Add machines to add capacity and bandwidth.
- Self-healing: Lost copies are rebuilt automatically within hours.
- Efficiency: About 1.5x storage overhead for cold data.

## Back-of-the-envelope Estimation

| Item                    | Calculation                                                            | Result                                                          |
| ----------------------- | ---------------------------------------------------------------------- | --------------------------------------------------------------- |
| Usable data             | Assumption                                                             | 100 PB                                                          |
| Raw capacity            | 40% hot x 3 copies + 60% cold x 1.5 (erasure coded): 40 x 3 + 60 x 1.5 | ~210 PB                                                         |
| Servers                 | 12 disks x 16 TB = 192 TB each. 210 PB / 192 TB = 1,100. At 70% full   | ~1,600 servers, ~19k disks                                      |
| Chunks                  | 100 PB / 128 MB = 780M, plus small-file overhead                       | ~1B chunks, ~2B objects                                         |
| Metadata size           | ~150 B per object or chunk x 2B                                        | ~300 GB of RAM, split over 8 partitions (~40 GB each)           |
| Metadata operations     | Open, list, stat, create, commit                                       | ~1M/s total, 125k/s per partition (from RAM)                    |
| Data throughput         | 1,600 servers x ~1.2 GB/s (10 GbE)                                     | ~2 TB/s peak                                                    |
| Disk failures           | 19k disks x ~3% per year                                               | ~570 per year, 1 to 2 per day                                   |
| Rebuild a failed server | 192 TB spread over ~1,000 peers at ~100 MB/s each                      | An hour or two in theory, several hours in practice (throttled) |
| Heartbeats              | 1,600 servers / 3 s                                                    | ~530 per second (tiny)                                          |

**The real bottleneck: not the disks. It is the metadata service (RAM size and operation rate) and repair traffic after failures. Data traffic scales by adding chunk servers, but the namespace must be partitioned carefully.**

## API Design

```text
— Public: S3-compatible REST (through LB + API gateway, handled by the File Gateway)
PUT    /{bucket}/{key}             (body = the data)          -> 200, ETag
GET    /{bucket}/{key}             [Range: bytes=0-1048575]   -> 206 or 200, data
HEAD   /{bucket}/{key}                                        -> size, ETag, time
DELETE /{bucket}/{key}                                        ->
GET    /{bucket}?prefix=2026/&delimiter=/&continuation-token=... -> list
POST   /{bucket}/{key}?uploads                                -> uploadId      (multipart)
PUT    /{bucket}/{key}?partNumber=3&uploadId=...              -> ETag of the part
POST   /{bucket}/{key}?uploadId=...   (list of parts)         -> complete

— Native client library (analytics jobs, bypass the gateway)
create(path), addChunk(file) -> {chunkHandle, [A, B, C]}, commitChunk(handle, length), close(file)
open(path) -> [{chunkHandle, offset, length, [servers]}], rename(a, b), delete(path), list(dir)

— Internal: chunk server
writeChunk(handle, offset, data, forwardTo[B, C])   readChunk(handle, offset, len)
heartbeat(load, free space)   blockReport([chunk handles + versions])   copyChunk(handle, fromServer)
```

> **In plain words.** The public API looks like S3 so existing tools work. Behind it the File Gateway uses the same native operations as the analytics jobs. Notice that the metadata service only hands out addresses. The bytes themselves travel between the client (or gateway) and the chunk servers.

Overwriting a key is done by writing a new file and swapping the namespace entry in one atomic step. Readers see either the old file or the new one, never half of each.

An ETag is a short fingerprint of a file's content, returned by the server. If the content changes, the ETag changes, like a hash.
For example, S3 uses MD5 for simpler uploads.

- For multipart uploads, S3 uses an ETag that combines the hashes of the other parts, so it is not a plain MD5 of the whole file.

## Initial Design

![Initial distributed file system design](image.png)

## Deep Dives

### 1. Chunks, Metadata, and Read Path

Stored in: Metadata RAM (namespace, file-to-chunk mappings, and chunk-to-server mappings). Chunk bytes and `.meta` checksum files are on chunk server disks (`/data/diskN/chunks/chunk_17_v4.dat`).

- Here, chunks are 128 MB.

![Chunk, metadata, and read path architecture](image-1.png)

- All the metadata is in RAM, but none of the file data is. Metadata is tiny compared with the files. Since it is in RAM, lookup takes about `~1 ms`.
  Yes, RAM is the main limit of this design, but it is addressed in later stages.

What is stored for `/videos/video.mp4` (300 MB)

1. A namespace entry:

```text
/               --> directory
|_videos        --> directory, owner alice, permissions rwx
    |_
      video.mp4  ->> file, file_id = 8812
```

2. A file record:

```text
file 8812:
    path: /videos/video.mp4
    size 300 MB
    status: CLOSED
    owner/ACL: alice, rw
    created: TS
    replication: 3
    chunks:     [17, 18, 19] <-- ordered list
```

3. Chunk records (one per chunk):

```text
chunk17: {file 8812, index 0, length 128 MB, version 3, checksum...}
....
chunk19: {file 8812, index 2, length 55 MB, version 3, checksum...}
```

4. Chunk locations:

```text
chunk 18 -> [A1, B1, C1]
.....
chunk 20 -> [A2, E1, F5]
```

In RAM, this data is held in a tree or a map from file ID to file record, and in a map from chunk ID to chunk record and its locations.

**We will have multiple machines for this:**
We split the files into groups using a hash of the file path. Each group is stored on one set of machines:

Each group has 3 machines with identical copies.

- How does a request find the right machine?
- The gateway keeps a small table: group 0 -> machine A, B, C; group 1 -> D, E, F, and so on.
- For `videos/video.mp4`, it works out group 2 and sends the request to X, Y, Z.

### 2. The Write Path and Replication Pipeline

![Write path and replication pipeline](image-2.png)

### 3. Replica Placement and Rack Awareness

Which three servers get a chunk? What goes wrong if you pick them at random?
Where the 3 copies of each chunk go is decided by the metadata service when the chunk is allocated.

What we do:
One copy on one rack and two copies on another rack: This survives any single server or rack failure. Only one copy crosses racks on write, and reads can use either rack.
Copying within the same rack is cheap because it uses only inexpensive in-rack bandwidth and still survives one server dying.

If we put 3 copies on 3 racks, it is safest, but every write sends 2 copies across the slower core network, which is more expensive.

### 4. Failure Detection, Repair, and Corruption

A chunk server disappears with 192 TB of chunks. How does the system notice and ensure every chunk has 3 copies again?

![Failure detection, repair, and corruption workflow](image-3.png)

If a whole rack dies, every chunk has at most two copies on one rack, so all chunks still have a copy. Repair runs for all chunks that lost copies, prioritized by how many copies are left.

Silent corruption (bit rot)? Each 64 KB block has a header checksum. Every read verifies it. A background scrubber reads all chunks slowly, for example every two weeks, to find rot before a second copy is lost. A bad copy is deleted and recopied from a good one.

If a server comes back after hours, its block report may list chunks that were rereplicated elsewhere. The metadata service sees extra copies and tells it to delete them. Old versions are stale and deleted.

### 5. Metadata Service, High Availability, and Scaling

The metadata service knows everything. What if it crashes? What if there are billions of files and the RAM is not enough?

Stored in:

- RAM of every replica of a partition: namespace, file-to-chunk mappings, chunk-to-server mappings, and leases.
- Disk of every replica: Raft edit log plus periodic checkpoints. Backups of checkpoints.

![Metadata service high availability and scaling architecture](image-4.png)

- First, the File Gateway looks up a path in its cached partition map, which identifies which hash range of paths belongs to which partition, and sends the metadata request to that partition leader.
- Second, each partition is a Raft group of three or five machines. The leader changes state in RAM and then replicates every change to its followers.
- Third, the leader appends the change to the edit log on disk, which is replicated by Raft, and replies to the client only after a majority has it.
- Fourth, the chunk server sends heartbeat and block reports to the leader and followers. From them, the leader learns the latest chunk locations. These are not stored on disk because each server knows best what it holds.

- A partition is not a big machine with sub-machines inside. It is a slice of data. It lives on 3 ordinary servers, and each server holds its own copy of that slice.

**What one ordinary metadata server looks like**

```text
Machine X (a normal server: CPU, 64 GB RAM, SSD disk, network)
+-----------------------------------------------------------+
| RAM:  partition 2's data                                  |
|       - folder tree of its files                          |
|       - file records and chunk lists                      |
|       - chunk locations                                   |
|                                                           |
| DISK: partition 2's edit log + checkpoint                 |
|                                                           |
| CPU:  the metadata program (handles requests)             |
+-----------------------------------------------------------+
```

- This is one ordinary machine. "Partition 2" is the data in its RAM and the log on its disk.

**Partition 2 = the same data on 3 such machines**

```text
Machine X               Machine Y               Machine Z
+------------+          +------------+          +------------+
| RAM: P2 data| <---->  | RAM: P2 data| <---->  | RAM: P2 data|
| disk: P2 log|  copy   | disk: P2 log|  copy   | disk: P2 log|
+------------+  by Raft +------------+          +------------+
  leader                  follower                follower
```

- There are no sub-machines. These are 3 normal servers that hold identical data and copy changes to each other.
- X (the leader) takes the requests, and Y and Z are standby copies.

**A machine can host more than one partition**

- In practice one server often holds several partitions, each as a separate piece of its RAM and its own log.

```text
Machine X               Machine Y
+----------------+      +----------------+
| P2 (leader)    |      | P2 (follower)  |
| P5 (follower)  |      | P5 (leader)    |
| P7 (follower)  |      | P7 (follower)  |
+----------------+      +----------------+
```

- This lets you move a busy partition to another server without buying a new one.

**What "partition" means, in one line**

- It is a name for "one slice of the file list and its 3 copies". The machines are ordinary servers, and a partition is data placed on them.

### 6. Erasure Coding and Hot or Cold Tiers

**THINK**
Three full copies mean 3x the storage. At 100 PB, that is a lot of money. Can data be as safe with less?

> **In plain words.** Instead of photocopying a book three times, cut it into 6 pieces and add 3 special "repair" pieces made from them. Any 6 of the 9 pieces are enough to rebuild the whole book. You store 9 pieces for 6 pieces of content, which is 1.5 times the book, and you can lose any 3 pieces.

1. New data is written with 3 full copies (fast to write, fast to read, simple to repair).
2. A background job finds closed files that have not been read for about 30 days (cold data).
3. The encoder reads a group of 6 chunks, computes 3 parity chunks (Reed-Solomon 6+3), and writes the 9 pieces on servers in different racks or zones.
4. The metadata service changes the file's chunk map to "erasure coded" and drops the extra replicas. Storage drops from 3x to 1.5x.
5. Reads of cold data fetch the needed data pieces directly. If one is missing or slow, the reader fetches parity pieces and recomputes the missing piece.

> **Stored in:** Data and parity chunks are ordinary chunks on chunk server disks. The group layout (which 9 chunks form a stripe) is in metadata RAM and the edit log.

|                   | 3 copies                    | Erasure coding 6+3                               |
| ----------------- | --------------------------- | ------------------------------------------------ |
| Storage cost      | 3.0x                        | 1.5x                                             |
| Failures survived | 2 copies lost               | any 3 of 9 pieces lost                           |
| Normal read       | One server, one chunk       | One server (data pieces are stored whole)        |
| Repair cost       | Copy 1 chunk                | Read 6 chunks to rebuild 1 (6x network)          |
| Small files       | Fine                        | Poor: stripe overhead, so pack small files first |
| Best for          | Hot, frequently read, small | Cold, large, rarely read                         |

**Tiering:** Hot data (from the last few days) is on SSD or fast disks with 3 copies. Warm data is on HDD with 3 copies. Cold data is on dense HDD and erasure-coded. Archive data is on tape or very cold storage with long restore times. A lifecycle rule moves data down the tiers by age.

### 7. Consistency, Appends, Deletes, and Small Files

| Topic                       | Rule                                                                                                                                                                                                                            |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Consistency of a new object | Visible only after the file is closed and the Raft-committed namespace entry exists. After PUT returns, every GET and LIST operation sees it (read-after-write).                                                                |
| Overwrite                   | Write a new file, then atomically replace the namespace entry. Readers get the old or the new, never a mixture. Old chunks are garbage later.                                                                                   |
| Immutability                | Closed files never change. This makes replicas trivially consistent: all copies of a chunk are identical and checked by checksums.                                                                                              |
| Appends                     | Optional. A single writer holds the lease and appends to the last open chunk. HDFS allows this. GFS also offered concurrent "record append" with at-least-once semantics (duplicates possible). Our S3-style API has no append. |
| Delete                      | The metadata service moves the file into a trash folder (a rename). After a retention period (for example 7 days), a garbage collector removes it from the namespace.                                                           |
| Reclaiming space            | Chunk servers send block reports. In its reply, the metadata service lists chunks that no file owns anymore, and the server deletes them lazily. Orphans from failed uploads go the same way.                                   |
| Writer dies holding a lease | The lease expires. The metadata service performs lease recovery: it asks the replicas of the last chunk for their lengths, uses the smallest common length, and closes the file.                                                |
| Rename and list             | Rename and list are namespace-only operations and are fast because they move no data. List by prefix walks the namespace tree in order, in pages.                                                                               |

**The small files problem**

> **In plain words.** Each file costs about 150 bytes of metadata RAM, whatever its size. A billion 1 KB files would use 150 GB of RAM to store only 1 TB of data, while a chunk size that is a billion times larger would waste disk space. Many tiny files are bad for this design.

| Fix                                    | How                                                                                                                                                                                         |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Pack small objects into big containers | The gateway appends small objects into a large container file (for example 128 MB) and stores only `{container, offset, length}` per object. Chunk server and metadata see few large files. |
| Small-object index in a database       | Keep the {key to container, offset} index in a sharded key-value store, not in the main namespace RAM.                                                                                      |
| Compaction                             | When many objects in a container are deleted, a background job rewrites the container without them.                                                                                         |

> **Stored in:** Trash entries are in the namespace (metadata RAM + log). Small-object containers are normal files on chunk servers. The small-object index is in a sharded key-value store.

## Data Model and Layout on Disk

<img src="data-model.svg" alt="Enhanced data model and layout diagram" width="100%">

<details>
<summary>Mermaid source</summary>

```mermaid
%%{init: {"theme": "dark", "flowchart": {"nodeSpacing": 32, "rankSpacing": 55, "curve": "basis"}, "themeVariables": {"fontSize": "15px", "lineColor": "#94a3b8", "primaryTextColor": "#f1f5f9", "edgeLabelBackground": "#1e293b"}}}%%
flowchart LR
    subgraph Metadata["Metadata plane"]
        direction TB
        RAM["<b>Metadata service RAM</b><br/>Rebuilt from checkpoint + edit log<br/><br/>namespace: /buckets/photos/2026/cat.jpg -> file_id 8812<br/>dir entries are a tree<br/>file 8812: size 300 MB, status CLOSED,<br/>owner, ACL, created, replication 3,<br/>chunks [17, 18, 19]<br/>chunk 17: version 4, length 128 MB,<br/>checksum of whole chunk<br/>chunk 17 locations: [A, B1, B2]<br/>from reports, not persisted<br/>lease: file 8812 open for client X until 12:10"]
        Log["<b>Edit log on disk</b><br/>Append-only, replicated by Raft<br/><br/>#1001 CREATE /buckets/photos/2026/cat.jpg file 8812<br/>#1002 ALLOCATE chunk 17 for file 8812<br/>#1003 COMMIT chunk 17 length 128 MB<br/>#1004 CLOSE file 8812 size 300 MB<br/><br/>checkpoint every 1M entries:<br/>full copy of namespace (fsimage)"]
    end

    subgraph Storage["Storage and naming"]
        direction TB
        Disk["<b>Chunk server local disk</b><br/><br/>/data/disk3/chunks/chunk_17_v4.dat<br/>128 MB of file bytes<br/><br/>/data/disk3/chunks/chunk_17_v4.meta<br/>CRC32 for every 64 KB block:<br/>2,048 checksums<br/><br/>chunk server keeps a list of all chunks it holds<br/>sent to metadata as a block report"]
        S3["<b>S3-style naming</b><br/>File Gateway<br/><br/>bucket + key -> path<br/>s3://photos/2026/cat.jpg<br/>= /buckets/photos/2026/cat.jpg<br/><br/>bucket metadata: owner, region,<br/>versioning, ACL<br/>lives in namespace too<br/><br/>multipart upload: each part is a file;<br/>complete stitches chunk lists<br/>no data is copied"]
    end

    subgraph Estimate["Capacity estimate"]
        direction TB
        Sizes["<b>Sizes</b><br/><br/>metadata: about 150 B per file or chunk<br/>chunk: 128 MB<br/>100 PB / 128 MB = 800M chunks<br/>plus small-file overhead<br/>about 2B objects -> 300 GB RAM<br/>across 8 partitions<br/><br/>chunk server: 12 x 16 TB disks<br/>holds about 1.5M chunks"]
    end

    Log -->|rebuilds| RAM
    RAM -->|maps chunks to| Disk
    RAM -->|namespace naming| S3
    Disk -->|capacity| Sizes
    S3 -->|capacity| Sizes

    classDef card fill:#1f2937,stroke:#64748b,color:#f1f5f9,stroke-width:1.5px
    class RAM,Log,Disk,S3,Sizes card
    style Metadata fill:#0f172a,stroke:#475569,stroke-width:1.5px,color:#e2e8f0
    style Storage fill:#0f172a,stroke:#475569,stroke-width:1.5px,color:#e2e8f0
    style Estimate fill:#0f172a,stroke:#475569,stroke-width:1.5px,color:#e2e8f0
```

</details>

## Final Design

![Final distributed file system design](image-5.png)
