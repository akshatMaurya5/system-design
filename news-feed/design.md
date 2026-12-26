# News Feed

Design the home feed of a social app like Twitter/X, Instagram, or LinkedIn. Users can post text, photos, or videos and follow other users. When they open the app, they see recent posts from people they follow, newest first.

The main challenge is that one post by a user with 50 million followers has to appear in 50 million feeds, while each of those people expects the feed to load well under a second.

Scale: 500M users, 300M daily active users (DAU)
Average followers per user: 200

## Functional Requirements

- Create a post.
- Follow and unfollow a user.
- View the home feed: posts from people I follow, newest first, with infinite scrolling.
- View a user's profile timeline: only that user's posts.
- Delete my own post.
- Like and comment (we only cover the counts shown in the feed).

## Non-Functional Requirements

AP or CP?

- If the feed is a few seconds late, nobody is hurt. If the app is down or slow, everyone notices. So A > C.
- Feed latency: p99 under 300 ms.
- Post-to-feed delay: a few seconds (under 10 seconds for normal users).
- Availability: 99.99%.
- Consistency: eventual.
- Durability: posts are never lost.
- Read-to-write ratio: ~30:1.

## Back-of-the-Envelope Estimation

- Feed reads: 300M DAU × 10 opens/day = 3B/day, or ~35K/s on average and ~100K/s at peak.
- New posts: 100M/day = ~1.2K/s, with a peak of ~4K/s.
- Fan-out writes (push): 100M posts × 200 followers = 20B/day, or ~230K/s on average and ~700K/s at peak (Redis `ZADD`).
- If we pulled instead: 100K feed reads/s × 200 followees = 20M lookups/s [too much].
- One celebrity post: 50M followers × 1 `ZADD` at ~200K/s = ~250 seconds of the whole fleet's capacity for one post.
- Feed cache size: 100M posts/day × 300 IDs × ~40 B = ~1.2 TB (about 40 Redis nodes with replicas).
- Post storage: ~100M posts/day × ~1 KB = 100 GB/day.
- Media storage: 30% of posts with media × 500 KB × 100M = ~15 TB/day, in S3 behind a CDN.
- Follow graph: 500M users × 200 edges × 2 tables × 16 B = ~3 TB.

`ZADD` sets members in a sorted set with associated numeric scores:

```redis
ZADD leaderboard 100 "John" 200 "Alice"
ZRANGE leaderboard 0 1 WITHSCORES
```

Output:

```text
John 100
Alice 200
```

- `ZADD` adds members with scores.
- `ZRANGE leaderboard 0 1` gets the first two members (lowest scores first).
- `WITHSCORES` also returns their scores.

The real bottleneck is not storage or the write rate; it is fan-out for a few accounts. Using a hybrid approach keeps the read path to a handful of memory lookups.

## API Design

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/v1/posts` | Create a post |
| `GET` | `/v1/posts/{postId}` | Get a post |
| `DELETE` | `/v1/posts/{postId}` | Delete a post |
| `GET` | `/v1/feed?cursor=&limit=20` | Get the home feed |
| `GET` | `/v1/users/{userId}/posts?cursor=&limit=20` | Get a user profile timeline |
| `POST` | `/v1/users/{userId}/follow` | Follow a user |
| `DELETE` | `/v1/users/{userId}/follow` | Unfollow a user |
| `POST` | `/v1/media/upload-url` | Generate a presigned S3 upload URL |
| `POST` | `/v1/posts/{postId}/like` | Like a post |

The cursor is a bookmark, like “give me the 20 posts older than this one.” We do not use page numbers because new posts arrive all the time, so page 2 could shift under the user and show duplicates.

- `POST /v1/posts` carries an idempotency-key header so a retried request does not create two posts. Media goes straight to S3 through a presigned URL.

## Simplest Initial Design

![Basic news feed design: a user sends a request to the feed service, which reads posts and follows from SQL.](image.png)

## Deep Dives

### 1. Fan-Out on Write (Push)

![Fan-out-on-write flow: a post is saved, published to Kafka, and processed by workers that fetch followers and add the post to each follower's Redis feed.](image-1.png)

5. The worker asks the social graph (Cassandra `followers`) for Alice's followers, 1,000 at a time.
6. For each follower, it runs `ZADD feed:{followerId} {postTime} {postId}`, then `ZREMRANGEBYRANK feed:{followerId} 0 -301` to keep only the newest 300.

For example, Alice has three followers: Bob, Carol, and Dan. She posts at 10:00:00, and the post ID is 777. The worker runs three commands:

```redis
ZADD feed:bob 17000000000 777
ZADD feed:carol 17000000000 777
ZADD feed:dan 17000000000 777
```

Now Bob opens the app: `ZREVRANGE feed:bob 0 19` returns his newest post IDs in one Redis call.

- Cutting waste: We only push to followers who have been active in the last 30 days (`last_active_at`). When an inactive user returns, rebuild their feed once by pulling.

### 2. Celebrity Problem and the Hybrid (Push + Pull)

- Decide who is a celebrity: `follower_count > 1,000,000`, stored as `user.is_celebrity`. The fan-out worker checks this flag and skips fan-out for celebrity posts.
- Celebrity posts are cached: on post creation, we also run `ZADD` on `timeline:{celebId}` (the latest 50 posts). This list is read by millions, so it is replicated across Redis nodes and also cached in feed-service memory for a second or two.
- On read, merge: the feed service reads Bob's pushed IDs, looks up which celebrities Bob follows, reads their `timeline:{celebId}` lists, and merges everything by time.

![Hybrid feed read: the feed service merges pushed post IDs with celebrity timelines pulled from Redis.](image-2.png)

- Step 3: It reads `celebs:BOB` (a Redis set filled from Cassandra) to find the celebrities Bob follows, filtered by `is_celebrity` and cached for one hour.
- Step 4: For each celebrity, it reads `timeline:{celebId}` for posts newer than the cursor window.

| Edge case | Handling |
|---|---|
| User follows 500 celebrities | Cap how many celebrity timelines we merge per page (say, the 50 most recently active ones). The others appear on scroll. |
| Account crosses 1M followers | Flip `is_celebrity`. Old pushed posts stay in feeds; new posts are pulled. |

### 3. Feed Storage and Pagination

What exactly is stored per feed? How do you page through it? What if the feed is missing?

A feed is a bookshelf of ticket numbers, not the books. We keep only post IDs in Redis because they are small and never change. The actual posts—author, text, and likes—are fetched when we show them, so an edit or a like-count update never touches the 200 feeds.

```text
feed:bob (ZSET)
score (post timestamp in ms)    member (postId)
170000                          7780
170001                          7982
170101                          7989
... (~newest 300 only)
```

Cursor pagination:

- First page: `ZREVRANGEBYSCORE feed:bob +inf -inf 0 20`. The response includes `nextCursor=170008` (the score of the last post).
- Next page: `ZREVRANGEBYSCORE feed:bob +170008 -inf 0 20`.
- If a new post arrives meanwhile, nothing shifts because we ask for posts older than this cursor rather than requesting “page 2.”
- For ties within the same millisecond, use Snowflake post IDs as scores. The ID contains the time, so it is unique and sorted.

Cache miss:

This happens for returning inactive users, new users, or after a Redis node loss. The feed service rebuilds the feed after reading that user's follows. This requires about 200 follow reads to fetch the latest ~20 posts from each user in `user_posts`, merge them, and write the top 300 to `feed:{userId}` before serving. This full model is used only as a fallback, so its cost is paid rarely.

Post cache:

Popular posts are requested by many users, so `post:{postId}` is cached with a one-day TTL. Like and comment counts are stored separately with a short TTL. A few seconds of staleness is acceptable because the counts change often.

### 4. Ranking

Instead of showing the feed strictly by time score, score each candidate post by how much the user might care about it and show the highest-scoring posts first. This is a sorting step added at read time; the storage design does not change.

1. The feed service gathers about 200–500 candidate IDs from `feed:{userId}` and celebrity timelines.
2. It calls a ranking service with the candidates and the user ID.
3. The ranker computes a score per post from features such as how recent the post is, how close the viewer is to the author (past likes, replies, and profile visits), post engagement so far, media type, and a penalty for posts the viewer has already seen.
4. The top 20 by score are returned. The cursor now has to remember scores and already-shown IDs, not only the time.

| Approach | Benefit | Cost |
|---|---|---|
| Newest first | Simple, predictable, cursor = timestamp | You may miss good posts below the fold. |
| Hand-made score (recency × affinity) | Cheap, explainable | Needs tuning. |
| ML model | Best relevance | Feature store, model serving, and a latency budget (about 50 ms for ranking). |

### 5. The Social Graph: Follow, Unfollow, and Deletes

Stored in Cassandra: `followers` has partition key `user_id`, and `following` has partition key `user_id`. Follower count is in SQL `users`.

```text
follow(bob, alice)
INSERT INTO following (user_id, followee_id) VALUES (bob, alice)
INSERT INTO followers (user_id, follower_id) VALUES (alice, bob)
UPDATE users
SET follower_count = follower_count + 1
WHERE user_id = alice;  (async)
Seed Bob's feed with Alice's last ~10 posts so that the feed is not empty.
```

## DB and Schema

```mermaid
%%{init: {"theme":"dark"}}%%
flowchart TB
    Title["Data model: tables and Redis keys"]

    Cassandra(("Cassandra<br/>(big, write-heavy data)"))
    SQL(("SQL (PostgreSQL)<br/>(users, small)"))

    posts["<div style='width:360px; text-align:left'><b>posts</b><br/>post_id PK (time-ordered ID)<br/>author_id<br/>text, media_urls<br/>created_at, deleted</div>"]
    user_posts["<div style='width:360px; text-align:left'><b>user_posts</b> (one user's posts)<br/>author_id (partition key)<br/>post_id (clustering, newest first)<br/>Profile pages and celebrity pull path</div>"]
    users["<div style='width:360px; text-align:left'><b>users</b><br/>user_id PK, handle, name<br/>follower_count<br/>is_celebrity (follower_count &gt; 1M)<br/>last_active_at</div>"]
    followers["<div style='width:360px; text-align:left'><b>followers</b> ('who follows me?')<br/>user_id (partition key)<br/>follower_id (clustering)<br/>Read by the fan-out worker to fetch follower IDs</div>"]
    following["<div style='width:360px; text-align:left'><b>following</b> ('whom do I follow?')<br/>user_id (partition key)<br/>followee_id (clustering)<br/>Read to find which celebrities a user follows</div>"]
    post_counters["<div style='width:360px; text-align:left'><b>post_counters</b> (Cassandra counter table)<br/>post_id<br/>likes, comments, reposts<br/>Approximate; updated asynchronously</div>"]

    Note["Followers and following store the same edges twice,<br/>so either direction can be read from one partition"]
    Redis["<div style='width:560px; text-align:left'><b>Redis (rebuildable caches)</b><br/><code>feed:{userId}</code>: ZSET; newest ~300 pushed post IDs, scored by post time<br/><code>timeline:{celebId}</code>: ZSET; latest 50 celebrity posts, pulled at read time<br/><code>post:{postId}</code>: HASH; cached post body, TTL 1 day<br/><code>celebs:{userId}</code>: SET; celebrities this user follows</div>"]

    Cassandra -.-> posts
    Cassandra -.-> user_posts
    SQL -.-> users

    posts --- followers
    user_posts --- following
    users --- post_counters

    followers --- Note
    following --- Note
    post_counters --- Note

    Note --- Redis

    classDef datastore fill:#17212b,stroke:#7cb7e8,stroke-width:2px,color:#f1f5f9
    classDef table fill:#202b36,stroke:#8293a3,stroke-width:1px,color:#f1f5f9
    classDef annotation fill:#332d19,stroke:#d6bd62,color:#fff4c2
    classDef cache fill:#173126,stroke:#71c58a,stroke-width:2px,color:#e8f5ec

    class Cassandra,SQL datastore
    class posts,user_posts,users,followers,following,post_counters table
    class Note annotation
    class Redis cache
```

| Store | Holds | Partition/shard key |
|---|---|---|
| Cassandra `posts` | Every post once | `post_id` |
| Cassandra `user_posts` | Profile timeline, celebrity pull source | `author_id` |
| Cassandra `followers`, `following` | Graph edges | `user_id` |
| SQL `users` | Profile, flags, counts | `user_id` |
| Redis | Feed, timeline, post cache, celebrity sets | Hash of the key |

## Final Design

![Final news feed design: API gateway, social graph and post services, Kafka fan-out workers, Cassandra, SQL, Redis, and S3 with a CDN.](image-3.png)
