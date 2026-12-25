# 07. Caching, Queues & Event-Driven Systems

> **Beginner Intuition:** **Caches** make reads 100x faster by serving hot data from RAM instead of disk. **Message Queues** make writes resilient by letting slow work happen in the background without blocking the user.

---

## 1. Caching Patterns (When to Use Each)

```mermaid
sequenceDiagram
    participant App as API Server
    participant Cache as Redis Cache (<1 ms)
    participant DB as Primary DB (5-50 ms)

    App->>Cache: 1. GET key
    alt Cache Hit
        Cache-->>App: Return cached value immediately
    else Cache Miss
        Cache-->>App: null
        App->>DB: 2. SELECT row
        DB-->>App: Return row
        App->>Cache: 3. SET key + TTL (with jitter)
    end
```

| Pattern | How It Works | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Cache-Aside (Lazy Loading)** *(Default)* | **Reads:** Check Redis -> on miss, read DB -> populate Redis with TTL. **Writes:** **Update DB first, then *delete/invalidate* cache** (never blindly overwrite). | Only caches data actually requested; can degrade to DB if protected by circuit breakers / rate limiting | First request is a miss; an unguarded Redis outage at 15k+ RPS will overwhelm the DB |
| **Write-Through** | App writes to Cache AND DB synchronously before returning. | Usually fresh reads with no cold-miss penalty | Higher write latency (2 writes); concurrent out-of-order writes or direct DB edits can still cause staleness |
| **Write-Back (Write-Behind)** | App writes to Cache immediately, flushes to DB asynchronously later. | Ultra-fast writes (great for counters/likes/views) | **Data loss risk** if cache node crashes before flushing to DB |

### Eviction Policies
- **LRU (Least Recently Used):** Default for most apps — drops items not accessed recently.
- **LFU (Least Frequently Used):** Best when popularity matters more than recency (e.g., viral videos, trending products).
- **Always set a TTL (Time-To-Live)** so stale keys self-heal even if an invalidation event is missed.

---

## 2. The 3 Classic Cache Failure Modes (FAANG Favorites!)

| Failure Mode | What Happens | Exact Fix |
| :--- | :--- | :--- |
| **Cache Stampede (Thundering Herd)** | One ultra-hot key expires -> 10,000 concurrent requests miss cache and slam the DB simultaneously. | **Mutex / Singleflight lock** (only 1 request queries DB, others wait) OR **proactive background refresh** before TTL expires. |
| **Cache Penetration** | Attackers query non-existent IDs (`id=-999`) that are never in cache -> every request hits the DB. | **Cache empty/null results** with short TTL (30–60s) OR place a **Bloom Filter** in front of the DB *(note: zero false negatives; standard Bloom filters don't support deletes — use a Counting Bloom filter or periodic rebuild)*. |
| **Cache Avalanche** | Thousands of keys expire at the exact same second (or Redis cluster restarts) -> DB melts. | **Add random TTL jitter** (e.g., `60m + rand(0..10m)`) + circuit breakers + multi-AZ Redis replicas. |

---

## 3. Message Queues vs. Event Streams (SQS/RabbitMQ vs. Kafka)

```mermaid
flowchart TD
    P["Producer (Order Service)<br/>Partition Key: user_id"]
    T["Kafka Topic: orders<br/>Partitions: P0, P1, P2"]
    C1["Consumer Group A<br/>(Email Workers)"]
    C2["Consumer Group B<br/>(Analytics / Billing)"]
    DLQ["Dead Letter Queue<br/>(Poison Pills after N retries)"]

    P --> T
    T --> C1
    T --> C2
    C1 -.->|"Failed retries"| DLQ
```

| Dimension | Traditional Queue (SQS, RabbitMQ) | Distributed Event Log (Apache Kafka) |
| :--- | :--- | :--- |
| **Message Lifecycle** | Deleted as soon as a consumer acknowledges (`ACK`) it | Retained on disk for days/weeks; consumers commit their own **offset** *after* processing |
| **Fan-Out / Replay** | 1 message -> 1 worker (unless paired with SNS/exchanges) | Multiple independent consumer groups can read & **replay** the exact same stream |
| **Ordering & Parallelism** | Best-effort (or FIFO queues with lower throughput) | Strictly ordered **within each partition**; **max active consumers per group = partition count**; use `acks=all` + `min.insync.replicas` for durability |
| **Best For** | Background jobs (resize image, send email, webhook retry) | High-throughput event streaming, audit logs, CDC, microservices decoupling |

---

## 4. Production Async Guardrails (Senior/Principal Must-Knows)

1. **Delivery Semantics:** Networks can drop ACKs, so assume **At-Least-Once delivery** (duplicates WILL happen). Never assume "exactly-once" magically works across external systems.
2. **Idempotency Keys:** Every state-changing write/event (especially payments!) carries a unique `idempotency_key` (UUID). Enforce a unique constraint on `idempotency_key` **inside the same ACID DB transaction** as the state change (never store it in a separate Redis call — that creates a dual-write crash window!).
3. **Transactional Outbox Pattern:** Never do `DB.commit()` followed by `Kafka.publish()` naively — if the server crashes in between, the event is lost forever. Instead, write the event to an `outbox` table **inside the same DB transaction**, and have a relay/CDC worker (e.g., Debezium) publish it to Kafka. *(Outbox delivery is still at-least-once, so downstream consumers MUST be idempotent!)*
4. **Dead Letter Queue (DLQ):** After `N` retries with exponential backoff + jitter, move poison-pill messages to a DLQ and fire an alert so one bad payload never blocks the entire queue. *(Note: moving failed records to a retry queue can break per-partition ordering.)*
5. **Saga Pattern:** For multi-service workflows (e.g., Reserve Inventory -> Charge Card -> Ship Order) where distributed 2PC locks are too slow, run local transactions per service (**Orchestration** via a central coordinator or **Choreography** via events) and execute **compensating transactions** (refund / release stock) if a downstream step fails.

---

## 5. Real-World Industry Combos ("Use X Together With Y")

| Real-World Stack | Companies Using It | What Problem It Solves Together | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Redis (Cache-Aside) + Singleflight + TTL Jitter + SQL Read Replicas** | **Amazon, Instagram, Twitter/X** | Redis serves hot 20% in `<1ms`; Singleflight stops 1-key stampedes; TTL jitter stops avalanches; SQL Read Replicas absorb long-tail cold misses. | Eventual staleness until cache invalidation/TTL expires; extra moving parts to monitor. |
| **PostgreSQL + Transactional Outbox (Debezium CDC) + Kafka + Idempotent Consumers** | **Stripe, Uber, LinkedIn, DoorDash** | Guarantees **zero lost events** between DB commit and Kafka publish; consumers safely handle duplicate deliveries using DB idempotency keys. | Slight async delay (`50–500ms`) vs. synchronous calls; requires running Debezium/CDC connectors. |
| **API Server -> AWS SQS (Priority Queues) -> Auto-Scaling Workers + DLQ** | **Shopify, Notion, SaaS Apps** | Offloads slow tasks (emails, PDFs, webhooks, video transcoding) so HTTP APIs reply in `<50ms`; poison pills isolate in DLQ instead of blocking healthy jobs. | User doesn't get immediate result (needs `202 Accepted` + polling/webhook/notification). |
| **Bloom Filter + Redis Null-Caching + DB** | **Medium, Pinterest, Google Bigtable** | Blocks attackers/bots querying millions of non-existent IDs (`id=-999`) from ever reaching the database. | Standard Bloom filters can't delete keys and have small false-positive rate (~1%). |
