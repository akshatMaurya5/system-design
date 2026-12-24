# WhatsApp System Design

Design a chat app where two people or a group can send messages, photos, and videos to each other. Messages should arrive almost instantly. Sent, delivered, and read ticks should update later if the receiver is offline. Messages are private: even our servers cannot read them.

## Scale and latency

- 2 billion users
- 500 million users online at peak
- 100 billion messages per day
- Target latency: under about 200 ms from send to the other phone when both users are online

## Functional requirements

- Send and receive 1:1 text messages in real time
- Provide delivery and read receipts
- Receive messages sent while offline
- Support group chats
- Send photos, videos, and documents
- Show online status, last seen, and typing indicators
- Send push notifications
- Keep messages private with end-to-end encryption

## Non-functional requirements

- **Durability:** No messages are lost after the first tick.
- **Latency:** Under 200 ms p99 between two online users in one region.
- **Ordering:** Messages are in order within one conversation.
- **Delivery semantics:** At least once on the wire, exactly once on the screen. Retries are allowed; duplicates are removed.
- **Availability:** 99.99% for sending and receiving.
- **Scale:** 500 million concurrent connections and 3 million messages/s at peak.
- **Privacy:** End-to-end encryption.
- **Presence consistency:** Eventually consistent; being a few seconds off is fine. “Online” may lag slightly.
- **Efficiency:** Low battery and data use.

## Back-of-the-envelope estimates

- **Messages:** 100B/day → about 1.2M/s average, with about 3M/s at peak.
- **Events (with receipts):** Each message also creates about two receipts → about 3.5M events/s average and 9M/s at peak.
- **Open connections:** 500M online devices → 500M WebSockets.
- **Heartbeats:** 500M / 30s → about 17M pings/s.
- **Session writes:** 500M sessions refreshed every 2 minutes → about 4M Redis writes/s.
- **Message size:** About 100B of text, or about 1KB with headers and encryption → about 3GB/s at peak.
- **Inbox storage:** About 5% of messages pending at a time, at 1KB each → about 3M writes/s at peak.
- **Media:** 5% of messages carry media at about 150KB each → about 750TB/day and 22PB for 30 days.

## API design

![API design, WebSocket frames, REST calls, and message examples](image.png)

![WebSocket and REST API examples, including message identifiers](image-1.png)

`clientMsgId` is generated on the client so that a retry does not send the same message twice.

### Case 1: Successful send

1. Alice sends `"ok"`.
2. Her phone creates `clientMsgId=abcde` and stores `[abcde, "ok", clock icon]` locally. The clock means the message has not yet been sent to the server; the phone may still be sending or may have no network.
3. The phone sends `[abcde, to: bob, "ok"]`.
4. The server checks `(alice, abcde)`. It has not seen this ID, so it saves the message as `msgId=1001` and saves the inbox row and the mapping `(alice, abcde) → 1001`.
5. The server acknowledges with `{abcde, msgId: 1001}`.
6. The phone updates the local row with `msgId=1001` and shows ONE TICK.

### Case 2: The acknowledgment is lost

If the acknowledgment is lost, the client retries with the same ID. The server finds that `1001` already exists, sends the acknowledgment again, and the local row is updated. The phone still shows ONE TICK.

### Case 3: The send is lost

If the send is lost and the server never receives it, the client retries. The flow then proceeds as in Case 1.

## Initial design

![Initial chat design with clients, API gateway, chat server, and SQL storage](image-2.png)

## Deep dives

### 1. Connections and routing a message

Every phone keeps one connection open to a chat gateway. We keep a phone book in Redis, such as “Bob is on gateway seven.” To deliver a message, the Message Service looks Bob up in the phone book and asks gateway seven to push the message down to Bob’s connection. The message is saved first, so a crash cannot lose it.

![Message routing through chat gateways, the Message Service, Redis, and Cassandra](image-4.png)

- If a user is online, they are connected to a gateway. Otherwise, they are offline and the sender sees only one tick.

#### Why gRPC?

- gRPC is used for internal hops.
- It sends binary Protocol Buffers instead of JSON text, so messages are smaller and cheaper to encode and decode.
- It runs over HTTP/2 and keeps a few long-lived connections open, with many calls multiplexed on each. There is no new connection or handshake per message.
- This is part of the 200 ms budget, so every millisecond counts.
- A `.proto` file defines the call, for example, `PushToConnection(userId, deviceId, msgId, payload)`. The gateway and the Message Service cannot disagree on fields.
- Each call has a timeout.

#### Why a direct call at 3M messages/s, without an intermediate queue?

The Message Service is stateless. At 3M messages/s, spread across instances, each handling about 10K messages/s, that is about 300 instances, or about 500 with headroom. The gateway spreads requests over all instances.

#### Why not the alternatives?

- **REST with JSON:** Larger payloads require more CPU to parse, and a connection per request is usually heavier at 3M messages/s.
- **Kafka between the gateway and the service:** It adds latency (a write, a read, and a consumer) and does not provide an immediate answer. It is suitable for fan-out jobs.
- **Redis Pub/Sub per gateway:** It works, but has no delivery confirmation, so a failed push cannot be detected quickly.

### 2. Delivery guarantees, offline users, and receipts

If Bob is not connected, the message goes into his inbox. A push notification wakes his phone; the phone connects, and the server hands over everything waiting, oldest first. Each handover is confirmed by the phone, and only then is the inbox row removed.

![Offline message delivery, inbox draining, push notifications, and receipts](image-5.png)

### 3. Group chats

Save the message once, tell Alice “got it,” and let a background worker deliver copies to the members. For each member, store only a tiny pointer, such as “there is a new message in group `g_5`,” rather than another copy of the message.

![Group message fan-out using Kafka workers and per-member inbox pointers](image-6.png)

Example:

**`group_messages`**

| group_id | msg_id | sender_id | cipherText |
|---|---:|---|---|
| `g_5` | `1001` | `alice` | `{001}:dslfjasdf` |

**`inbox`**

| recipient_id | msg_id | type | payload |
|---|---:|---|---|
| `bob` | `1001` | `GRP_PTR` | `{group_id: g_5, msg_id: 1001}` |
| `carol` | `1001` | `GRP_PTR` | `{group_id: g_5, msg_id: 1001}` |
| `bob` | `2001` | `MSG` | `{001}:dsfldslk` |

**Receipt (a small row in the sender’s inbox)**

| recipient_id | msg_id | type | sender_id | payload |
|---|---:|---|---|---|
| `alice` | `2050` | `RECEIPT` | `bob` | `{for: 1001, status: READ}` |

### 4. Photos, videos, and documents

![Encrypted media upload to S3 and delivery through a CDN](image-7.png)

### 5. Online status, last seen, and typing

“Online” means “does this user have an open connection right now?” We already know this from the session. We do not notify all of a user’s contacts when they come online; a phone app subscribes only to the person whose chat is open on the screen.

**Stored in:** Redis. `session:{userId}` exists when the user is online; `lastseen:{userId}` is a timestamp. Typing is not stored anywhere; it is a short frame relayed through gateways.

1. Bob’s phone connects to the gateway, which writes `session:BOB`; Bob now counts as online.
2. Alice opens her chat with Bob. Her phone sends `presence.subscribe {bob}` over the WebSocket.
3. The gateway checks whether `session:bob` exists in Redis. If so, it answers “online”; otherwise, it reads `lastseen:bob` and answers with the last-seen time, for example, “last seen today at 1400 hrs.”
4. While Alice’s chat is open, changes to Bob’s presence are sent to her phone as a small `presence` frame. When she leaves the chat, the subscription ends.
5. When Bob disconnects, his gateway deletes `session:bob` and writes `lastseen:bob = now`.
6. **Typing:** Alice’s phone sends `typing {to:bob}`. The server relays it to Bob’s connection if he has one. It is never saved and expires on its own; the phone shows it for around five seconds.

### 6. Encryption

- Each phone has a public key, like a padlock available to anyone, and a private key that never leaves the phone. To send Bob a message, Alice’s phone uses Bob’s public key to lock it. Only Bob’s private key can open it. The servers store locked boxes but never hold the key to open them.
- This is represented in the SQL table `prekeys`, which stores only public keys (identity keys, signed prekeys, and a batch of one-time prekeys). Phones keep all private keys and session keys in local storage. The inbox in Cassandra holds only ciphertext.

**Flow:**

1. Bob’s phone creates its keys and uploads only the public-key parts to the server (`prekeys`).
2. Alice’s phone calls `GET /keys/bob` to get Bob’s public keys. The one-time prekey is used up.
3. Using Alice’s private key and Bob’s public key, Alice’s phone computes a shared secret with the Signal Protocol (X3DH). Bob’s phone can compute the same secret later; nobody else can.
4. The shared secret is turned into a new key for each message. A stolen key opens only one message.
5. The first message includes what Bob needs to compute the same secret. After that, the server just relays ciphertext.
6. Bob’s phone uses its keys to open the message and show it.

### 7. Database and schema

![Database schema for inbox and group messages in Cassandra, user and group data in SQL, and client-side message history](image-9.png)

### 8. Scaling hot paths

- **500 million open connections:** Use a separate gateway tier of around 2,500 simple servers, with 200,000 connections each, behind a load balancer. Add servers as the number of users grows. Gateways hold no business logic.
- **3 million session lookups/s:** Shard Redis by user ID and use replicas for reads.
- **4 million session refreshes/s:** Refresh every 2 minutes, not on every ping. Do this in batches. Heartbeats stay inside the gateway.
- **3 million inbox writes/s:** Use a Cassandra cluster of around 300 nodes, partitioned by recipient ID, so load spreads evenly.
- **Groups of 1,000 members:** Save the message once and fan it out through Kafka workers in parallel batches. Use pointers instead of copies.
- **Large events, such as New Year’s midnight:** Message volume may spike several times over. Scale gateways and workers ahead of time; a queue absorbs the burst.

### 9. Failure scenarios

![Failure scenarios and their user-visible effects, system responses, and safeguards](image-10.png)

### 10. Final design

![Final system design showing API gateway, media service, group and user service, chat gateways, Message Service, Redis, Cassandra, Kafka workers, and push notifications](image-11.png)

**Group and User Service:**

- It stores data describing people and groups, not messages. It knows which people and phones exist, who is in each group, and what their public encryption keys are.
