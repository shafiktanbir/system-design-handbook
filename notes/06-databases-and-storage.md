# 06. Databases, Indexing & Storage Scaling

> **Beginner Intuition:** Picking the right database is 80% about your **access patterns** (how you read and write data) and **consistency needs**. Start with **PostgreSQL (SQL)** unless a concrete scale or data-model bottleneck forces NoSQL.

---

## Database Selection Decision Tree

```mermaid
flowchart TD
    Q1{"Need ACID transactions,<br/>joins, or financial integrity?"}
    Q2{"Large binary media<br/>(images, video, PDFs)?"}
    Q3{"Full-text search,<br/>fuzzy match, or facets?"}
    Q4{"High write RPS (>1k-5k)<br/>or append-only chat/logs?"}
    Q5{"Sub-ms hot reads, sessions,<br/>or leaderboards?"}

    SQL["Relational SQL / NewSQL<br/>(PostgreSQL / Spanner)"]
    S3["Object Storage<br/>(AWS S3 + Pre-signed URLs + CDN)"]
    ES["Search Engine<br/>(Elasticsearch / OpenSearch)"]
    WIDE["Wide-Column / Time-Series<br/>(Cassandra / DynamoDB / ClickHouse)"]
    REDIS["In-Memory Store<br/>(Redis)"]
    DOC["Document / Graph Store<br/>(MongoDB / Neo4j)"]

    Q1 -->|"Yes"| SQL
    Q1 -->|"No"| Q2
    Q2 -->|"Yes"| S3
    Q2 -->|"No"| Q3
    Q3 -->|"Yes"| ES
    Q3 -->|"No"| Q4
    Q4 -->|"Yes"| WIDE
    Q4 -->|"No"| Q5
    Q5 -->|"Yes"| REDIS
    Q5 -->|"No"| DOC
```

---

## 1. SQL vs. NoSQL at a Glance

| Dimension | Relational SQL (Postgres, MySQL) | NoSQL (DynamoDB, Cassandra, MongoDB) |
| :--- | :--- | :--- |
| **Schema** | Strict, structured tables with foreign keys | Flexible (document, key-value, wide-column, graph) |
| **Transactions** | Strong **ACID** guarantees (Atomicity, Consistency, Isolation, Durability) | Often **BASE** (Basically Available, Soft state, Eventual consistency) |
| **Scaling** | Vertical first -> Read Replicas -> Sharding (harder) | Built-in horizontal sharding out of the box |
| **Storage Engine** | Typically **B-Tree** (great for reads & range queries) | Often **LSM-Tree** (Cassandra/RocksDB — ultra-fast sequential writes) |
| **Best For** | Payments, orders, inventory, user accounts, SaaS | Chat history, IoT/telemetry, social feeds, shopping carts |

---

## 2. Storage Engines: B-Tree vs. LSM-Tree (Senior+ Signal)

- **B-Tree (PostgreSQL, MySQL InnoDB):** Updates data in place on fixed-size pages (`4–16 KB`). Fast point & range reads, slightly slower random writes due to page splits.
- **LSM-Tree (Cassandra, ScyllaDB, RocksDB):** Appends writes sequentially to an in-memory **MemTable** + **Write-Ahead Log (WAL)**, then flushes immutable **SSTables** to disk and compacts in the background. **Blazingly fast writes**, slightly slower reads (mitigated by **Bloom Filters**).

---

## 3. Indexing (Exhaust This in Stage 1 Before Scaling!)

An index is a sorted lookup structure (usually a B-Tree) that turns a slow `O(N)` full-table scan into a fast `O(log N)` seek.

| Concept | Rule of Thumb |
| :--- | :--- |
| **Composite Index Order** | Put **equality (`=`)** columns first, then **range (`>`, `<`, `BETWEEN`)** columns (`(user_id, created_at DESC)`). Leftmost prefix rule applies! |
| **Covering Index** | Include all queried columns in the index so the DB answers from the index alone without touching the table heap. |
| **Write Tax** | Every extra index slows down `INSERT`/`UPDATE`/`DELETE` because the DB must update every index. Don't over-index write-heavy tables. |
| **Pagination** | Prefer **Cursor-based (Keyset) pagination** (`WHERE id < last_id LIMIT 20`) over `OFFSET 100000` (which scans and discards 100k rows). |

---

## 4. Replication (Scaling Reads & High Availability)

| Topology | How It Works | Pros | Watch Out For |
| :--- | :--- | :--- | :--- |
| **Single-Leader (Primary + Read Replicas)** *(Default)* | All writes go to Primary; async WAL streaming updates Read Replicas. | Scales read-heavy apps; automatic failover standby | **Replication Lag:** User writes a post, immediately refreshes, and doesn't see it ("stale read"). Fix: **Read-your-writes** (route user's own reads to primary for 2–5s). |
| **Multi-Leader** | Multiple primaries accept writes (e.g., US + EU regions). | Low write latency across continents | **Write conflicts** (two users edit the same row simultaneously) — hard to resolve. |
| **Leaderless (Dynamo / Cassandra)** | Client writes to `W` nodes, reads from `R` nodes out of `N` replicas. | Ultra-high availability (`W + R > N` gives **quorum overlap**, reducing stale reads — though not full linearizability) | Sloppy quorums, clock-skew LWW lost updates, hinted handoff, read repair complexity. |

### How Many Replicas Should You Run? (Production Numbers)
- **Minimum for HA (Failover):** `2` nodes (`1 Primary + 1 Standby` in a second AZ — e.g., AWS RDS Multi-AZ).
- **Standard Production Default (`N = 3`):** **`1 Primary + 2 Replicas`** across **3 Availability Zones (AZs)** — survives an entire AZ outage and allows quorum voting (`2/3`).
- **High-Read Scaling:** Add **Read Replicas** (`2, 3, 5+`) as Read RPS grows (`~5k–20k reads/s` per indexed SQL replica), **after** putting Redis in front of hot keys.

> **Common Confusion: *"Why can't Redis + Singleflight alone replace SQL Read Replicas?"***
> 1. **Long-Tail Cache Misses (10,000 *different* keys):** **Singleflight** only collapses **10,000 requests for the *same* hot key** (`product:iphone_17`). Even with a 90% Redis hit rate on `100k RPS`, the remaining `10k/s` misses are usually **10,000 different cold keys** (`order:881`, `profile:994`, ...) — Singleflight cannot merge different keys, so all `10k/s` hit SQL!
> 2. **Complex SQL Queries:** Redis only does simple key lookups (`GET key`). Dynamic filters (`WHERE ... JOIN ... ORDER BY`), dashboards, and reports must run on **SQL Read Replicas**.
> 3. **RAM vs. Disk Cost:** Caching the hot 20% (`100 GB`) in Redis RAM is cheap; storing 100% of a `10 TB` DB in RAM costs 20x–50x more than SSD Read Replicas.
> 4. **Crash Failover:** Redis is an ephemeral cache — if your Primary SQL DB dies at 3 AM, only a **SQL Replica** can be promoted to Primary!

### Real-World Industry Guide: Which Topology Should You Pick?

| Replication Topology | Real-World Companies & Use Cases | When YOU Should Choose It |
| :--- | :--- | :--- |
| **Single-Leader** *(Default — 90% of apps)* | **Stripe, Shopify, GitHub, Banking, SaaS** *(PostgreSQL / MySQL / AWS RDS)* | **Your default choice** for almost every app and interview. Zero write conflicts; use *sync* replication to 1 standby for payments (`RPO = 0`) and *async* to read replicas for speed. |
| **Multi-Leader** | **Google Docs, Notion, Calendars, Offline-first mobile apps** | Only when users across continents (or offline devices) **must** write locally with low latency and you can handle conflict resolution (CRDTs / LWW). |
| **Leaderless** | **Amazon Cart, Netflix Viewing History, Discord / WhatsApp Chat** *(Cassandra / ScyllaDB / DynamoDB)* | When **always-on write availability** and massive write throughput (`10k+ writes/s`) matter more than strict ACID transactions. |

---

## 5. Partitioning vs. Sharding (Scale DB Last!)

> **Plain-English Difference (Never Confuse Them Again!):**
> - **Partitioning** = Splitting a large table into smaller pieces **inside the SAME database server** (by columns or by date/range).
> - **Sharding** = **Horizontal Partitioning across MULTIPLE separate database servers** (each shard has its own CPU, RAM, and disk).
> - *Rule:* **All sharding is horizontal partitioning, but not all partitioning is sharding!**

### Side-by-Side Comparison: Vertical Partitioning vs. Table Partitioning vs. Horizontal Sharding

| Dimension | Vertical Partitioning *(Split Columns)* | Table Partitioning *(1 DB, Split Rows)* | Horizontal Sharding *(Multi-DB, Split Rows)* |
| :--- | :--- | :--- | :--- |
| **What Gets Split?** | Columns into separate tables (`users_core` vs. `users_profile`) or tables into separate service DBs (`orders_db`, `users_db`) | Rows into child tables on the **same DB** (e.g., `orders_2025`, `orders_2026`) | Rows across **separate DB servers** (`Shard 1`, `Shard 2`, `Shard 3`) using a **Shard Key** |
| **Exact Industry Timing (When to Do It)** | **Early–Mid Stage:** Wide rows bloat RAM buffer pool, or splitting a monolith into microservices | **Mid Stage (`100M+` rows / `500 GB+`):** Indexes slow down & deleting old data (`DELETE`) causes lock/vacuum storms | **Late Stage ONLY:** Peak Write RPS **`> 1k–5k/sec`** OR storage exceeds **multi-TB** on 1 machine |
| **How Industries Do It** | Move bulky/cold columns (`bio`, `settings_json`, `blobs`) out of hot login/auth tables; or split by domain (`payments_db`) | PostgreSQL `PARTITION BY RANGE (created_at)` — dropping 1-year-old data becomes an instant `DROP TABLE orders_2024` | Route via **Shard Key** (`user_id`, `tenant_id`, `channel_id`) using **Vitess** (MySQL), **Citus** (Postgres), or app-level router |
| **Why It Wins** | Keeps hot rows tiny so **10x more rows fit in RAM**; zero distributed complexity | Faster B-Tree indexes (smaller partitions) + instant archiving with **full single-DB ACID** | True **horizontal write scaling** & unlimited storage across `N` independent machines |
| **Senior Trade-Offs (What Hurts)** | Needs a `JOIN` (or extra query) when you actually need both hot + cold columns; still bounded by 1 DB's write ceiling | Still **1 machine's CPU/write ceiling** (doesn't scale writes past 1 primary!) | **No cross-shard JOINs**, no cross-shard ACID transactions, hot-key skew, and painful live resharding |

### Horizontal Sharding Architecture (How Requests Reach the Right Shard)

```mermaid
flowchart TD
    APP["Stateless API Servers"]
    ROUTER["Shard Router / Proxy<br/>(Vitess / Citus / App Hash Ring)<br/>Shard Key: user_id or tenant_id"]
    S1["Shard 1 (DB Server A)<br/>Users 0% - 33%<br/>Primary + Read Replica"]
    S2["Shard 2 (DB Server B)<br/>Users 34% - 66%<br/>Primary + Read Replica"]
    S3["Shard 3 (DB Server C)<br/>Users 67% - 100%<br/>Primary + Read Replica"]

    APP -->|"Query with user_id=42"| ROUTER
    ROUTER -->|"hash(42) -> Shard 1"| S1
    ROUTER -->|"hash(88) -> Shard 2"| S2
    ROUTER -->|"hash(19) -> Shard 3"| S3
```

**3 Common Sharding Strategies:**
1. **Hash / Consistent Hashing (Default):** `hash(user_id)` spreads writes evenly across shards (great for uniform load, bad for range scans across users).
2. **Range-Based:** `user_id 1–10M -> Shard 1`, `10M–20M -> Shard 2` (easy range queries, **risk:** newest shard gets 90% of active traffic = hot spot!).
3. **Directory / Lookup Table:** A small cached table maps `tenant_id -> shard_id` (flexible for moving giant enterprise customers to dedicated shards, e.g. Slack/Shopify).

### Consistent Hashing — How It Actually Works & How to Implement It

**1. Why Simple Modulo (`hash(key) % N`) Fails:**
Suppose you have 4 servers (`% 4`) and 3 keys with hashes `10, 11, 12`:
- With `% 4`: `10 -> S2`, `11 -> S3`, `12 -> S0`.
- Add a 5th server (`% 5`): `10 -> S0`, `11 -> S1`, `12 -> S2` — **almost EVERY key (`~80%`) suddenly moves!** For a cache, that causes an instant **80% cache-miss storm**; for a DB, it forces copying 80% of your terabytes.

**2. How the Hash Ring Works (Clock-Face Analogy — 3 Steps):**
1. Imagine a circular **clock face** (`0` to `2^32 - 1`). Hash each **server name** (`hash("Server-A")`, `hash("Server-B")`, `hash("Server-C")`) to place them around the circle.
2. Hash any **key** (`hash("user:42")`) onto the same circle, then **walk clockwise** until you hit the first server — **that server owns the key**.
3. If you add `Server-D` between `A` and `B`, **ONLY the keys between `A` and `D` move** (`~1/N` of keys); every other key stays untouched!

**3. How You Actually Implement It in Code (Zero Magic!):**
```text
Data Structure: Sorted Array (or Balanced BST / TreeMap) of (hash_position, server_id)
Virtual Nodes:  Insert each physical server 100-200 times ("Server-A#1".."Server-A#100")
                so the ring stays evenly balanced (give bigger servers more vnodes!)
Lookup(key):    pos = md5/murmur3(key)
                Binary Search sorted array for first entry >= pos  --> O(log M)
                If past the end, wrap around to index 0!
```

**4. Real Tools That Already Have It + What You Must Pair With It:**
- **Don't build from scratch in production!** Already built into **Cassandra / ScyllaDB**, **DynamoDB**, **Memcached (`ketama`)**, **Nginx / Envoy (`consistent` hash)**, and **Redis Cluster** *(uses `16,384` fixed hash slots — same goal, simpler rebalancing)*.
- **3 Things You MUST Pair With Consistent Hashing:**
  1. **Replication (`RF = 3`):** Save each key on the first clockwise server **plus the next 2 distinct physical servers** (skipping duplicate vnodes of the same machine!) so a crashed node never loses data.
  2. **Health Checks / Gossip Protocol:** Routers need live membership health checks (e.g., etcd/Consul/Gossip) so traffic skips dead nodes automatically.
  3. **Hot-Key Protection:** Consistent hashing balances *key count*, **not** *celebrity traffic* — still pair it with caching or key salting for viral keys.

### Classic Sharding Trade-Offs & Traps (Why They Happen, How to Fix & Trade-Offs)

| Trap | Why It Happens | Exact Fix & Architecture | The Trade-Off You Pay |
| :--- | :--- | :--- | :--- |
| **1. Hot Keys / Celebrity Problem** | Sharding by `user_id` sends all `50k req/s` for a celebrity (`id=999`) to **1 single shard**, melting it at 100% CPU while other shards sit at 5%. | **Writes (Key Salting):** Append random `0..9` (`999_0..9`) so writes spread across 10 shards (`5k/s` each). **Reads:** Serve celebrity profile/posts from **Redis + CDN** (0 DB hits). | Reading the total count now needs a **scatter-gather** (read all 10 salted keys and sum them) + extra logic to detect celebrity IDs. |
| **2. Cross-Shard Joins & Transactions** | `users` lives on Shard 1 and `orders` lives on Shard 3 — Shard 1 cannot see Shard 3's disk, so network joins are painfully slow. | **1. Co-location (Best):** Shard **both** `users` & `orders` by `user_id` so Alice's data lives on the same shard. **2. Denormalize:** Copy `user_name` into `orders`. **3. App-layer join.** | Denormalized fields can go **stale** (need async sync); co-locating by `user_id` means lookup by `order_id` alone requires scatter-gather (unless `shard_id` is embedded in `order_id`). |
| **3. Live Resharding (4 -> 8 Shards)** | Shards hit 85% disk — you must split them with **zero downtime** and **zero lost live writes**. | **4-Step CDC Pipeline (Vitess / Stripe):** 1. Provision new shards -> 2. Stream old + live rows via **WAL/CDC** (`VReplication`) -> 3. Shadow-read verify (`0%` diff) -> 4. Flip router & retire old shard. | Temporarily **doubles DB & network costs**, takes days/weeks of careful SRE ops, and naive app-level dual-writes risk silent data drift. |

### Real-World Production DB Setups (How Companies Wire Them & Why)

| Company / System | Exact DB Architecture & Setup | What Problem It Solved & Why They Chose It |
| :--- | :--- | :--- |
| **Stripe / Banking / SaaS** | **PostgreSQL** (`1 Primary + 1 Sync Standby + Read Replicas` + **PgBouncer**) -> sharded by `account_id` only at massive scale | **Problem:** Zero lost money, zero double-charges, strict ACID ledgers. **Why:** Single-leader Postgres gives bulletproof transactions; PgBouncer prevents thousands of API servers from exhausting DB connections. |
| **Instagram** | **Sharded PostgreSQL** (thousands of logical shards mapped to physical Postgres nodes using custom 64-bit IDs) + **Redis** + **S3/CDN** | **Problem:** Billions of photos & likes outgrew 1 Postgres server. **Why:** Kept SQL reliability & simple schema while scaling writes/storage horizontally across logical shards; images live in Blob/CDN, never in Postgres. |
| **Slack / YouTube / Shopify** | **Sharded MySQL via Vitess** (or **PostgreSQL via Citus**) — automated shard routing, connection pooling, and online resharding | **Problem:** Needed horizontal write scaling for millions of workspaces/stores without rewriting all SQL queries. **Why:** Vitess/Citus acts as a smart proxy that hides sharding complexity from app code. |
| **Discord / WhatsApp** *(Chat)* | **ScyllaDB / Cassandra** (`Leaderless`, `Replication Factor = 3`, partitioned by `(channel_id, bucket)`, LSM-Tree) | **Problem:** Trillions of chat messages (`10k–1M+ writes/sec`) — B-Tree SQL couldn't keep up with random write I/O. **Why:** LSM-Tree sequential writes + built-in leaderless sharding absorb massive message bursts with low P99 latency. |
| **Amazon Cart / Uber Trips** | **Amazon DynamoDB** (managed Key-Value / Wide-Column, auto-sharded by partition key + **DAX/Redis**) | **Problem:** Black Friday / rush-hour spikes where downtime = lost revenue. **Why:** Serverless auto-scaling, single-digit ms latency, and `RF=3` multi-AZ replication with zero DBA ops. |
| **Airbnb / E-Commerce Search** | **PostgreSQL (Source of Truth)** -> **CDC (Debezium + Kafka)** -> **Elasticsearch** | **Problem:** SQL `LIKE '%wifi pool%'` melts the DB under full-text + geo + filter queries. **Why:** Keep writes safe in Postgres and sync asynchronously into Elasticsearch's Inverted Index for `<50ms` search & facets. |

---

## 6. SQL Isolation Levels, Search, Geo-Indexing & Media Uploads

### SQL Isolation Levels (Quick Reference)
| Level | Prevents | Still Possible |
| :--- | :--- | :--- |
| **Read Committed** *(Postgres default)* | Dirty reads | Non-repeatable reads, phantom reads, lost updates |
| **Repeatable Read / Snapshot** | Dirty & non-repeatable reads | **Write Skew** (two txns read same snapshot & violate an invariant) |
| **Serializable** | All anomalies (behaves as if run sequentially) | Highest contention / retry overhead |

### Specialized Indexes & Media Pipelines (High-Frequency FAANG Prompts)
- **Full-Text Search & Autocomplete:** Use an **Inverted Index** (Elasticsearch + BM25 scoring) for search, a **Trie** (prefix tree cached in memory/Redis) for search-as-you-type autocomplete, and **Vector Indexes (HNSW)** for semantic/AI search.
- **Geospatial / Proximity (Uber, Yelp, DoorDash):** Convert `(lat, lng)` into **Geohash** (string prefix grid — watch out for boundary edge cases, check 8 neighbors), **Quadtree** (adaptive density tree in memory), or **Google S2 / Uber H3** hexagonal grids.
- **Large Media Uploads (YouTube, Instagram, Google Drive):** Never proxy `100 MB` uploads through your API servers! Issue a short-lived **Pre-signed S3 URL** so clients upload directly to Object Storage (with multipart/resumable chunks), then trigger async transcoding (**HLS / DASH** adaptive bitrate) via S3 event -> Queue.
- **OLTP vs. OLAP:** Keep live user traffic on **OLTP** (row-oriented Postgres/DynamoDB) and stream events via CDC/Kafka into a columnar **OLAP** warehouse (ClickHouse / BigQuery / Snowflake) for heavy analytics.
