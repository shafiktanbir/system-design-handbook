# 01. Core System Design Fundamentals

> **Definition:** System design is managing trade-offs when resources are finite and components inevitably fail.

A Principal Engineer does not draw a 20-box diagram on minute one. Every component introduces latency, operational cost, failure modes, and consistency headaches. You earn every box with numbers or a concrete failure scenario.

---

## The 4 Pillars of System Design

### 1. Scalability
How a system handles growing load (traffic, data volume, or team complexity) without degrading latency or correctness.

| Dimension | Vertical Scaling (Scale Up) | Horizontal Scaling (Scale Out) |
| :--- | :--- | :--- |
| **Mechanism** | Bigger CPU, more RAM, faster NVMe on one machine | Add more commodity machines behind a load balancer |
| **Complexity** | Low — no code or architecture changes | Higher — requires stateless apps, coordination, partitioning |
| **Ceiling** | Hard hardware limit + single point of failure (SPOF) | Near-linear scaling with no single hardware ceiling |
| **When to use first** | Early stage, primary SQL DB before sharding | Stateless API servers, workers, read replicas |

### 2. Consistency vs. Availability (CAP Theorem)
During a **network partition (`P`)** — when nodes cannot talk to each other across a broken network link (which inevitably happens in distributed systems) — you must choose between:

- **Consistency (`CP`):** Every read receives the most recent write or returns an error. Prefer when stale data causes financial or correctness bugs (bank ledgers, seat inventory, double-spend prevention).
- **Availability (`AP`):** Every request receives a non-error response, even if it may be slightly stale. Prefer when uptime matters more than instant global convergence (social feeds, product views, analytics counters).

> **Interview Habit:** Never say "we need both CP and AP." Explicitly name which endpoints require strong consistency (e.g., checkout/deduct inventory) and which tolerate eventual consistency (e.g., view counts, news feeds).

### 3. Reliability & Fault Tolerance
Assume every dependency will slow down, time out, or crash. Build blast-radius containment into the design:

| Pattern | What It Protects Against | Core Rule |
| :--- | :--- | :--- |
| **Rate Limiting** | Traffic spikes, abusive clients, noisy neighbors | Shed load at the edge (LB / API Gateway) before it hits DBs |
| **Retries (+ Jitter & Backoff)** | Transient network blips or brief restarts | Only retry idempotent operations; cap attempts to avoid retry storms |
| **Circuit Breakers** | Cascading failures from a slow/down downstream service | Trip open after error threshold; fail fast or serve fallback |
| **Dead Letter Queues (DLQ)** | Poison-pill messages blocking async workers | Move repeatedly failing jobs to DLQ for inspection and replay |

### 4. Communication Patterns
Choose the communication style based on whether the caller needs an answer right now:

| Style | Best For | Examples |
| :--- | :--- | :--- |
| **Synchronous (Request-Response)** | Immediate user feedback, strict validation, low-latency reads | REST / gRPC / GraphQL for login, balance check, URL redirect |
| **Asynchronous (Message Queues)** | Heavy compute, fan-out writes, slow/flaky third-party APIs | Kafka / RabbitMQ / SQS for email sending, video transcoding, feed fan-out, webhook delivery |

---

## The Golden Rule

> **Golden Rule:** *"Never add a box without a bottleneck."*

Start with the simplest architecture that works, then evolve strictly in response to measured or calculated ceilings.

---

## The 5-Stage Growth Progression

```mermaid
flowchart TD
    S1["Stage 1: Baseline<br/>Client -> API Server -> Database<br/>(Exhaust indexing & pagination first)"]
    S2["Stage 2: Edge & Horizontal Compute<br/>+ Load Balancer (Stateless APIs + Rate Limit)<br/>+ CDN (Static Assets)"]
    S3["Stage 3: Read Acceleration<br/>+ Redis Cache (Hot Reads)<br/>+ Connection Pooling (PgBouncer)"]
    S4["Stage 4: Async Decoupling<br/>+ Message Queue (Kafka / SQS)<br/>+ Background Workers + DLQ"]
    S5["Stage 5: Scale Database Last<br/>Read Replicas first<br/>Sharding ONLY at write/storage ceiling"]

    S1 -->|"CPU ceiling / SPOF / static media"| S2
    S2 -->|"High Read RPS / too many DB connections"| S3
    S3 -->|"Slow writes / fan-out / flaky 3rd-party APIs"| S4
    S4 -->|"Cache misses or >5k Write RPS / TB+ storage"| S5
```

| Stage | Architecture Addition | Exact Bottleneck That Triggers It | What to Exhaust First |
| :--- | :--- | :--- | :--- |
| **1. Baseline** | `Client -> API Server -> Database` | Initial launch / baseline correctness | **Exhaust indexing & pagination first** before adding any new infrastructure |
| **2. Edge & Horizontal Compute** | **Load Balancer** (stateless horizontal scaling + rate limiting) & **CDN** (static assets) | Single API server CPU/memory ceiling, SPOF, or heavy static media egress | Make API servers strictly stateless (move sessions out of app memory) |
| **3. Read Acceleration** | **Cache (Redis)** for hot reads & **Connection Pooling** (e.g., PgBouncer) | High Read RPS hammering the DB or too many open DB connections | Cache hot keys with TTL/invalidation strategy; pool connections before scaling DB |
| **4. Async Decoupling** | **Message Queue + Background Workers** | Slow writes, fan-out workloads, or flaky third-party APIs blocking HTTP threads | Return `202 Accepted` quickly; add idempotency keys and DLQs on workers |
| **5. Scale Database Last** | **Read Replicas** first; **Sharding** last | Read replicas when cache misses still overwhelm primary reads; **Sharding only when write RPS or storage ceilings force it** | Vertical scale + archiving + read replicas before paying the complexity tax of sharding |

---

## Quick Architecture Gut-Check

Before drawing any box on the whiteboard, ask yourself:
1. **What exact number (RPS, GB/day, MB/sec) or failure mode forces this box?**
2. **What breaks if this box goes down?**
3. **Is there a simpler stage earlier in the 5-stage ladder that solves this?**
