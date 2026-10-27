# Type-Ahead Search

## Functional Requirements

- Provide query suggestions.
- Rank suggestions.

## Non-Functional Requirements

- Ultra-low latency.
- Scalability at Google-level scale.

## Read Load

- Daily active users (DAU): 500 million.
- Daily searches: 5 billion.
- Average search throughput: 5 billion searches / 86,400 seconds = approximately 58,000 TPS.

## Data Model

### Storage and Analytics (Write-Optimized)

- **Purpose:** Archival and offline batch processing.
- **Technology:** AWS S3 and Apache Parquet.
- **Schema:** `query_string`, `timestamp`, `geo_location`.

### Serving Index (Read-Optimized)

- **Structure:** Trie (prefix tree).
- **Optimization:** Flatten the trie (for example, `"sys": ["system design", "sysadmin", ...]`).
- **Technology:** Redis cluster and DynamoDB.

## API Design

### 1. Autocomplete Endpoint (Read)

- **Request:** `GET /v1/autocomplete?query={prefix}&limit={k}`
- **Response:** JSON list of strings.
- **Protocol:** HTTP/2, to avoid a TCP handshake for every keystroke.
- **Note:** This is a read-only endpoint and is heavily cached.

### 2. Search Endpoint (Write)

- **Request:** `GET /v1/search?query={full_query}`
- **Action:** Returns search results (HTML/JSON) and logs query intent for analytics.
- **Note:** This is the "ground truth" data source for ranking models.

## High-Level Design

![High-level design](./Screenshot%202026-10-27%20at%2010.56.16 PM.png)

## Deep Dives

### 1. The Trie

We need to return the top five queries, so traversing the entire tree for each request would take too much time.

![Trie traversal](<Screenshot 2026-10-27 at 10.57.30 PM.png>)

We can flatten the tree by bubbling up frequently used queries from leaf nodes to the root during the offline build process.

![Flattened trie](<Screenshot 2026-10-27 at 11.00.15 PM.png>)

### 2. Multi-Level Caching

We need to reduce latency and handle hot-key meltdowns. For example, millions of requests per second for the letter "A" must be served at around 60,000 TPS.

Use a tiered caching system:

- **Client cache:** Use HTTP cache-control headers in the browser. For example, if a user types "sys" for "system design," backspaces, and types "sys" again, the second request can be served from the browser's local cache.
- **L1 cache (local RAM):** An in-memory LRU cache eliminates network I/O for the most common prefixes.
- **L2 cache (Redis):** A sharded Redis cluster serves as the main cache.

### 3. Zero Downtime

Follow a blue-green deployment strategy.

Updating the static dataset in DynamoDB from a Spark job without locking the database is critical. The offline Spark job can write to a new table, such as `v2`. Once that is complete, the job can update a configuration flag in AWS Systems Manager Parameter Store, after which serving can switch to `v2`.

This approach avoids locking the database.

Afterward, a message can be put onto a queue. Workers can retrieve the top 50,000 keys from the `v2` table and set or overwrite them in the Redis cluster.

![Zero-downtime update flow](<Screenshot 2026-10-27 at 11.11.38 PM.png>)

### 4. Real-Time Updates

The Kafka-to-S3 data lake pipeline may take time to build an accurate trie. Meanwhile, for the hot path, Apache Flink can process the Kafka stream in real time using a sliding window, such as the last 15 minutes.

This can detect spiking queries and put trending queries in a separate trending Redis cluster.

![Real-time updates](<Screenshot 2026-10-27 at 11.14.35 PM.png>)

## Final Design

![Final design](<Screenshot 2026-10-27 at 11.15.13 PM.png>)
