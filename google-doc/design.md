# Google Docs: Real-Time Collaborative Editor

Design a real-time collaborative editor in the browser.

## Initial design points

- Send small edits, not the whole document.
- One server owns each open document and orders all edits.
- The source of truth is an operation log, plus occasional snapshots.

## Clarifying questions

- What kind of documents are supported? Rich text, including bold text, headings, and lists.
- How many people can edit at once? Usually 1–5 people, and up to about 100 people in larger sessions; more people can view.
- How quickly must other users see edits? Within 200 ms.
- Must editing work offline? Yes; edits merge when the user reconnects.
- Is version history required? Yes; users can view and restore old versions.
- What permissions are needed? Owner, editor, commenter, viewer, and link sharing.
- What is the scale? 50M daily active users (DAU), with 5M connected at peak.
- Can an acknowledged edit ever be lost? No.

## Functional requirements

- Create, open, rename, and delete documents; organize them in folders.
- Edit formatted text, with several people editing the same document simultaneously.
- See other people's edits live, along with their cursors and selections.
- Share with people or by link using the roles owner, editor, viewer, and commenter.
- Comment on a range of text, reply to comments, and resolve them.
- View version history, see who changed what, and revert to a previous version.
- Continue editing offline and merge changes after reconnecting.

## Non-functional requirements

- **Convergence:** All clients end up with identical text.
- **Local latency:** A user's typing appears in under 15 ms.
- **Remote latency:** Other users see edits in under 200 ms (p99).
- **Durability:** An acknowledged edit is never lost.
- **Availability:** 99.99%; failover of a document owner takes a few seconds.
- **Ordering:** There is one total order of edits per document, as required for operational transformation (OT).

  OT is a technique that lets several people edit the same text at once and still end up with identical text.

- **Open time:** The document is visible in under 1 second.

## Back-of-the-envelope estimates

- **Concurrent connections:** 50M daily active users; about 10% are connected at peak, for 5M WebSocket connections.
- **Typing users:** 20% of connected users are typing, or about 1M typists.
- **Operations per second:** 1M typists × about 2 operations/s (keystrokes are batched about every 500 ms) = about 2M operations/s at peak.
- **Operation size:** Document ID, version, operation, author, and timestamp: about 100 bytes.
- **Ingest bandwidth:** 2M operations/s × 100 bytes = about 200 MB/s at peak.
- **Fan-out:** An average of 2 other people per document means about 4M outbound messages/s.

## API design

### REST (through the API gateway)

```text
POST   /v1/docs                          { title, folderId }          -> { docId }
GET    /v1/docs/{docId}                  -> { title, role, wsUrl, wsToken, version? }
POST   /v1/docs/{docId}/share            { principal, role }
PATCH  /v1/docs/{docId}                  { title | linkSharing }
GET    /v1/docs/{docId}/versions         -> [ { version, time, author } ]
POST   /v1/docs/{docId}/restore          { version }
POST   /v1/docs/{docId}/comments         { anchorStart, anchorEnd, text }
```

### WebSocket (through the WebSocket gateway), JSON or binary

```text
client -> server  { type: "op",       clientOpId, baseVersion, ops: [ insert(pos, text) | delete(pos, len) | format(pos, len, attrs) ] }
client -> server  { type: "cursor",   pos, selectionEnd }
server -> client  { type: "init",     text, version, users }
server -> client  { type: "ack",      clientOpId, version }
server -> client  { type: "op",       version, ops, authorId }
server -> client  { type: "presence", users: [ { id, name, cursor } ] }
```

> **In plain words:** REST is for one-time actions such as opening, sharing, and restoring. The WebSocket is for the live stream of edits. Each edit carries a `clientOpId`, so a resend after a dropped connection is recognized and not applied twice (idempotency, as in the payment design).

The `wsToken` is a short-lived token (about 60 seconds) from the Document Service. It says, “This user may open this document with this role,” so the WebSocket gateway does not have to ask the database about every connection.

## Initial design

![Initial whole-document editing design](image.png)

## Deep dives

### 1. Concurrent edits and operational transformation

The operation log in Cassandra stores the transformed operations in server order, keyed by `(doc_id, version)`. The current text is held in the document server's memory.

![Concurrent edits and operational transformation](image-1.png)

### 2. Edit path and one owner per document

![Edit path with one owner per document](image-2.png)

Background workers:

- **Snapshotter:** After about 1,000 new operations, rebuilds the whole text, saves a snapshot to S3, and updates the pointer in SQL. This makes opening a document fast.
- **Search indexer:** Updates the search index (Elasticsearch) with the document's new text, allowing users to search across their documents.
- **Notifier:** Sends notifications such as “Alice commented” or “Bob mentioned you.”

### 3. Opening a document

Opening a document has two phases. First, a normal web request asks, “May I open this, and what is my role?” and returns a short-lived pass. Second, the browser uses that pass to open the live connection, and the document owner sends the current text.

![Opening a document and loading its snapshot and operation tail](image-3.png)

- **Cassandra operations:**
  - Stores all operations, such as v1 through v2230.
  - Size per item: 100 bytes.
  - Written on every edit.
  - On open, only the tail is read.
- **S3 snapshots:**
  - Store the full text at certain versions, such as v1000 and v2000.
  - Size: 60 KB to a few MB.
  - Written once per about 1,000 operations.
  - Read on open (the latest snapshot) and for version history.

When opening a document, the system reads one snapshot plus a short tail of a few hundred operations. It never replays the whole history. If the document is already open on its owner, there is nothing to load because it is already in the document server's memory.

### 4. Presence and cursors

![Presence and cursor updates](image-4.png)

### 5. Operation log, snapshots, and version history

![Operation log, snapshots, and version history](image-5.png)

### 6. Offline edits and reconnect

1. While offline, the client continues applying edits locally and stores the operations and last known version in IndexedDB.
2. On reconnect, the client repeats steps 2–7 of the OpenFlow: token, WebSocket gateway, and owner.
3. The client tells the owner its last known version (for example, 40), and the owner sends the operations it missed (41–55).
4. The client transforms those operations against its pending ones, applies them, and sends its pending operations one at a time with `baseVersion` set to 55.
5. The owner transforms each pending operation against any newer operations, appends it, acknowledges it, and broadcasts it.

**Storage:** Browser: IndexedDB (pending operations and last version). Server side: nothing new.

### 7. OT or CRDT

Both solve the problem of two people editing at once. OT fixes conflicts by rewriting edits with the help of a server that sets the order. A CRDT gives every letter a permanent ID, so edits can say “insert after letter `#A17`” and never need rewriting, but every letter carries extra data.

### 8. Permissions, sharing, and comments

**Question: Where is access checked?**  
**Answer:** First, the Document Service checks access on `GET /docs/42`. It reads the SQL permissions, including group, domain, and link-sharing permissions. Then the WebSocket gateway validates the signed token. Finally, the document server rejects operation messages from viewers and commenters.

**Question: What happens if access is revoked while a person is connected?**  
**Answer:** The Document Service updates SQL and publishes to `doc:42:control`. The document server and gateways close that user's socket and stop sending data.

**Question: How does link sharing work?**  
**Answer:** It is stored in `docs.link_sharing` (`off`, `view`, or `edit`). The Document Service gives the user a token with the matching role, even to anonymous visitors.

**Question: What happens when group membership changes?**  
**Answer:** Membership is resolved at open time; a cached group lookup that is about one minute old is acceptable.

**Question: How are comments stored?**  
**Answer:** Comments are stored in SQL with `anchor_start` and `anchor_end` positions. They are not part of the text.

**Storage:** SQL (`permissions`, `docs.link_sharing`, and `comments`).  
**Redis pub/sub channel:** `doc:{id}:control` for revocations.

### 9. Data model and schema

```mermaid
flowchart TB
    Title["Data model: metadata in SQL, edits in an append-only log, snapshots in S3"]

    Docs["**SQL (PostgreSQL) docs**<br/>- doc_id PK<br/>- owner_id, title, folder_id<br/>- created_at, updated_at<br/>- latest_snapshot_version<br/>- link_sharing (off | view | edit)"]

    Permissions["**SQL permissions**<br/>- doc_id, principal (user | group | domain)<br/>- role (viewer | commenter | editor | owner)<br/>PK (doc_id, principal)<br/>index on principal ('docs shared with me')"]

    Comments["**SQL comments**<br/>- comment_id, doc_id, author_id<br/>- anchor_start, anchor_end (positions)<br/>- text, resolved, created_at<br/>anchors are moved by each edit"]

    Cassandra["**Cassandra ops (append-only)**<br/>PRIMARY KEY (doc_id, version)<br/>- op (insert/delete + position + text)<br/>- author_id, client_op_id, ts<br/>INSERT ... IF NOT EXISTS (one writer per version)"]

    S3["**S3 snapshots**<br/>s3://docs/snapshots/{doc_id}/{version}.json<br/>- full text + formatting<br/>written every ~1000 ops<br/>older snapshots kept for version history"]

    Redis["**Redis (temporary)**<br/>doc:{id}:owner = server7 (lease 30 s)<br/>doc:{id}:epoch = 41 (fencing)<br/>presence:{id}:{user} = cursor (15 s)<br/>PUBLISH doc:{id}:presence"]

    Memory["**Doc Server memory (one owner per open doc)**<br/>current text + version, last ~1000 ops (to transform late arrivals), connected clients and their last acknowledged version, recently seen client_op_id values (dedupe). Can always be rebuilt from snapshot + op log."]

    Title --- Docs
    Title --- Permissions
    Title --- Comments

    Docs --- Cassandra
    Permissions --- S3
    Comments --- Redis

    Cassandra --- Memory
    S3 --- Memory
    Redis --- Memory

    style Title fill:none,stroke:none
```

## Final design

![Final collaborative editor design](image-6.png)
