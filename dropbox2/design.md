# Dropbox

Design a cloud file storage and sync service. You can keep a folder on your laptop; whatever you put in it is safely stored in the cloud. It appears on your phone and other computers, can be shared with other people, and old versions can be restored.

## Assumptions

- Files are mostly small, but can be up to 50 (unit not specified).
- There are 500 million users, including 100 million daily active users (DAUs), with about two devices per user.
- Clients include a desktop sync client, a mobile app, and the web.
- When devices are online, changes reach them within a few seconds.
- If two devices edit the same file, neither change should be lost.
- Versions are retained for 330 days, after which old versions are cleaned up.
- Files and folders can be shared with viewing or editing access.
- Metadata is stored consistently after a commit, and every device sees the same history.

## Functional Requirements

- Upload a file of any size and download it again.
- Automatically sync changes across devices.
- Work offline and sync when back online.
- Share files and folders with others, with permissions.
- View version history and restore a version.
- Never lose data.
- Move, rename, and delete files.

## Non-Functional Requirements

- Durability: up to 99.99%, with up to 11 nines for stored bytes; practically, we never lose a file.
- Metadata consistency: everyone sees the same folder history.
- Sync latency: under five seconds to other online devices.
- Upload large files by sending only changed data; resume after a failure.
- Availability: 99.99% for uploads and downloads.
- Scalability: hundreds of millions of files and more.
- Cost: store each unique chunk only once.
- Security: encrypt data in transit and at rest; check access on every call.

## Back-of-the-Envelope Estimation

### File changes

100 million DAUs × 2 file changes per day = 200 million changes per day.

200 million / 86,400 seconds ≈ 2.3K commits/s; peak is approximately 7K commits/s.

These are metadata writes, which are straightforward for a shared SQL database.

### Upload bytes

200 million × approximately 1 MB of changed data on average = 200 TB per day.

200 TB / 86,400 seconds ≈ 2.3 GB/s; peak is approximately 7 GB/s.

### Metadata size

500 million users × 200 files = 100 billion files.

At approximately 300 bytes per file, that is 30 TB for files, or 200 TB with versions and chunk lists.

## API Design

- `POST /uploads/init`: Start uploading a file described by its chunk hashes. The response identifies missing chunks and provides a URL for each.
- `PUT <pre-signed URL>`: Upload one chunk directly to S3 via a pre-signed URL.
- `POST /files/commit`: Create a new version of a file from its chunks. Return `409` if the base version is out of date.
- `GET /files/<id>/revs/{rev}`: Get the manifest for one version and pre-signed download URLs.
- `GET /changes?ns=&cursor=`: Get everything that changed after this cursor.
- `GET /changes/longpoll?ns=&cursor=`: Wait up to 60 seconds for changes after this cursor.
- `POST /files/move`, `DELETE /files/{id}`: Move, rename, or delete files.
- `GET /files/{id}/revs`: Get a file's revisions.
- `POST /files/restore`: Restore a version.
- `POST /shares`: Create a share.

### Upload initialization

```http
POST /uploads/init
```

```json
{
  "namespaceId": "ns1",
  "path": "/work/report.doxz",
  "size": 349898,
  "chunks": [
    { "hash": "abcd", "size": 234324 },
    { "hash": "dcdf", "size": 435 }
  ]
}
```

```http
200 OK
```

```json
{
  "missing": [
    {
      "hash": "c4343",
      "url": "http://s3.../chunks/c4342...?X_AMZ-...0",
      "expiresIn": 900
    }
  ]
}
```

### File commit

```http
POST /files/commit
Idempotency-Key: oiuou...
```

```json
{
  "namespaceId": "ns1",
  "path": "/work/docs.xl",
  "baseRev": 6,
  "chunkHashes": ["a23f", "j21j3", "..."],
  "size": 24324
}
```

```http
200 OK
```

```json
{ "fileId": "f44", "rev": 56, "journalId": 4234 }
```

```http
409 Conflict
```

```json
{ "error": "CONFLICT", "latestRev": 7 }
```

```http
422 Unprocessable Entity
```

```json
{ "error": "MISSING_CHUNKS", "hashes": ["fasdfa..."] }
```

### Change retrieval

```http
GET /changes?ns=ns_1&cursor=342
```

```json
{
  "entries": [
    { "journalId": 4324, "fileId": "f3", "rev": 5, "op": "EDIT" }
  ],
  "cursor": 234,
  "hasMore": false
}
```

```http
GET /changes/longpoll?ns=ns2&cursor=3422&timeout=60
```

```json
{ "changes": true }
```

or

```json
{ "changes": false }
```

## Namespace

A namespace is an independently versioned file tree with its own ACL and ordered change journal.

- It owns the files, member list, and a monotonic `next_journal_id` counter.
- Personal drives and shared folders are the same kind of object; they differ only by type (`PERSONAL` or `SHARED`).
- A user's view is the union of mounted namespaces.

For example:

```text
ns_id: 9
type: SHARED
next_journal_id: 4822

members:
  ns_id: 9, user: alice, role: owner
  ns_id: 9, user: bob, role: editor

files:
  ns_id: 9, file_id: 88, name: plan.docs, latest_rev: 7
```

### Commit

```sql
UPDATE files SET latest_rev = 7
WHERE ns_id = 9 AND file_id = 77 AND latest_rev = 6;
-- Base revision check

INSERT INTO file_versions (ns_id, file_id, rev, ...)
VALUES (9, 77, 7, ...);

INSERT INTO journal (ns_id, journal_id, file_id, rev, op)
VALUES (9, 4821, 77, 7, 'EDIT');

UPDATE namespaces SET next_journal_id = 4822
WHERE ns_id = 9;
```

Sync is then `GET /changes?ns=9&cursor=4820`, which returns journal rows with `journal_id > 4820` for `ns_id = 9`.

With per-member trees, suppose Alice changes a file. Bob's edit must then be written to Alice's tree and every other member's tree. With 1,000 members, that is 1,000 writes per edit spread across many shards. Keeping all these copies in sync requires a distributed transaction or a retry process; the namespace model avoids this.

A commit writes one version and one journal row in one namespace. There is no fan-out to member trees.

The namespace lives on one shard, so a commit is a local transaction with no cross-shard coordination.

`baseRev` is checked against one `latestRev`. If Alice and Bob both edit from the same base revision, exactly one commit wins. With separate trees, the edits would land in different trees and would have to be merged.

Every member syncs from the same ordered change log using their own cursor, so everyone sees the same history in the same order.

The member table determines who can read and write. Removing a member requires changing one row, not cleaning up the tree.

## Uploading a File Through the Server

![Diagram showing a client uploading a file through an API gateway and file server to SQL metadata and S3 storage](image.png)

## Deep Dives

### 1. Chunking and Deduplication

**Question:** If you change one line in a 2 GB file, how can you avoid uploading the entire 2 GB file again?

**Solution:** Divide each file into chunks of about 4 MB and give each chunk a fingerprint (hash). A file version is then a list of fingerprints. When you edit a file, most chunks have the same fingerprints as before, so only the changed chunks need to be sent. This is like sending only the changed pages of a book instead of the whole book.

Chunks and metadata are stored in:

- S3, with chunk objects named `chunks/{sha256}`.
- PostgreSQL, with a `version_chunks` ordered list of hashes per file version and a `chunks` table.
- Redis, with keys like `chunk:{sha256}`.

![Diagram showing chunk-level deduplication: only the changed third chunk is uploaded for a new file version](image-1.png)

For example:

1. A file has three 4 MB chunks with hashes H1, H2, and H3. The third chunk is edited.
2. The client chunks the file again and hashes all three chunks, resulting in H1, H2, and H4. Only the third chunk has changed.
3. The client sends these hashes to the server. The server looks them up in Redis, then in the SQL `chunks` table, and reports that it has H1 and H2 but needs H4.
4. The client uploads only H4, sending 4 MB instead of 12 MB. The new version's list is [H1, H2, H4], while the old version still points to [H1, H2, H3]. The history is preserved without duplicating unchanged chunks.

#### Deduplication

- **Where it happens:** Check whether a chunk with this hash exists. This works across all files and users because each chunk is named by its content.
- **Chunk lookup path:** First run `Redis EXISTS chunk:{hash}`. On a cache miss, read the SQL `chunks` table. If the chunk exists, set the Redis key. If it does not, it is missing, so return a pre-signed upload URL.
- **Reference counting:** Every version that uses a chunk contributes a reference. When old versions expire after 30 days and the reference count reaches zero, the chunk can be deleted. A worker updates counts from `file.changed` events and performs a slower recheck before deletion.

In Redis, a key-value entry looks like `chunk:{sha256} = 1`; it indicates that the chunk exists. Entries that nobody has touched for 24 hours expire.

### 2. The Upload Flow

Uploading is a two-phase process:

1. Upload the chunks to S3; these are the file bytes.
2. Commit a new version to the database. A version exists only after the commit succeeds, so an incomplete upload is invisible and harmless.

![Diagram showing upload initialization, chunk lookup, direct chunk upload to S3, and a metadata commit](image-2.png)

1. The client calls `/uploads/init` with the path, size, and hash of every chunk. For example, chunk 3 has hash `cd324`.
2. The block service checks each hash, first in Redis and then in the SQL `chunks` table.
3. The server returns the missing hashes with one pre-signed URL for each. Chunks that already exist are skipped (deduplicated).
4. The client `PUT`s each missing chunk directly to S3. S3 checks the SHA-256 value signed into the URL, rejecting corrupted bytes. The sync flow is triggered after the upload completes.

   The client knows the full list of missing chunks from the `/uploads/init` response. It tracks which chunk `PUT` calls have returned `200` and which are still pending to show upload progress. Once no chunks remain, the client calls the commit API.
5. **Commit:** The client sends `POST /files/commit` with the ordered list of hashes, `baseRev`, and an idempotency key. The metadata service verifies that every hash exists; otherwise, it returns `422` with the missing chunks.
6. One SQL transaction runs on the namespace shard.

After the commit, Redis publishes to `ns:{nsId}` to wake other devices, and the outbox relay sends `files.changed` to Kafka or the workers.

**What do the workers do?** Generate thumbnails and previews, update search indexes and reference counts, and perform garbage collection, version cleanup, and orphan cleanup.

**What if the connection drops?** Suppose a 1 GB file has 256 chunks and Wi-Fi fails after chunk 100:

- Chunks 1–100 are already in S3. Nothing has been committed, so no one can see the uploaded file.
- When the network is back, the client repeats the `/uploads/init` call with the same hashes.
- The server now reports chunks 101–256 as missing, and the client continues.

### 3. Sync Across Devices

![Diagram showing a committed journal entry waking a long-polling device, which fetches changes and missing chunks](image-3.png)

### 4. Conflicts, Versions, and Deletes

Every commit specifies the version it started from (`base_rev`). The server accepts it only if that is still the latest version. If someone else committed first, the late commit is rejected with `409`, and the losing device keeps its edits as a separate "conflicted copy" file. Nobody's work is overwritten.

![Diagram showing two devices committing from the same base revision, with the later commit receiving a conflict](image-5.png)

### 5. Sharing and Permissions

- A shared folder is its own namespace with its own member list. Each member mounts it in their own tree like a shortcut because it has a single namespace ID. There is only one journal and one set of files, so everyone sees the same content and there is no copying.

For example:

1. Alice shares `/project` with Bob as an editor. If it is not already in its own namespace, the sharing service moves it into a new `SHARED` namespace and leaves a mount point in Alice's tree.
2. The service inserts `members(ns_id, bob, EDITOR)`.
3. The apps and devices see the new namespace in their list at the next sync and start long-polling it as well.
4. Every API call carries the namespace ID. The sharing service checks the caller's role (`OWNER`, `EDITOR`, or `VIEWER`) before the metadata service acts on it.

### 6. Database and Schema

![Database schema showing namespace-sharded metadata, file versions, ordered chunks, journal, outbox, members, and shared chunk storage](image-6.png)

### 7. Final Design

![Final architecture diagram showing clients, API gateway, backend services, Redis, SQL metadata, S3, Kafka, and workers](image-7.png)
