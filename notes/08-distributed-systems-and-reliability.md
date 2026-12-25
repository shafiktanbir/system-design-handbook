# 08. Distributed Systems, Consistency & Reliability

> **Beginner Intuition:** On a single computer, memory is instant and clocks agree. Across 100 servers, packets drop, clocks drift, and servers freeze for 10 seconds during GC pauses. Distributed systems design is how we keep correctness and uptime anyway.

---

## 1. CAP & PACELC Theorem (Principal Upgrade)

- **CAP Theorem:** Only applies **during a network Partition (`P`)** — choose **Consistency (`C`)** or **Availability (`A`)**.
- **PACELC Theorem (What happens when there is NO partition!):**
  - **If Partition (`P`):** trade off **Availability (`A`) vs. Consistency (`C`)**.
  - **Else (`E` — normal operation):** trade off **Latency (`L`) vs. Consistency (`C`)**.
  - *Examples (default vs. tunable):* **Cassandra** and **DynamoDB Global Tables** default to **`PA/EL`** (fast, available, eventually consistent), while single-region **AWS DynamoDB** supports strongly consistent leader reads (**`PC/EC`** option). **Google Spanner / CockroachDB** (and PostgreSQL with `synchronous_commit = remote_apply`) operate as **`PC/EC`**, whereas PostgreSQL with default *async* read replicas serves stale reads on replicas!

---

## 2. The Consistency Spectrum (Strongest -> Weakest)

```mermaid
flowchart TD
    STR["1. Strong / Linearizable<br/>All reads see the latest committed write immediately<br/>Use: Bank ledgers, Seat locks, Leader election"]
    CAUS["2. Causal Consistency<br/>Causally linked ops appear in order (reply never before comment)<br/>Strictly stronger than Read-Your-Writes"]
    RYW["3. Read-Your-Writes (Session)<br/>A user always sees their own recent writes immediately<br/>Use: Profile edits, New posts"]
    EVT["4. Eventual Consistency<br/>Replicas converge within ms-seconds if writes stop<br/>Use: View counts, Likes, DNS"]

    STR --> CAUS --> RYW --> EVT
```

---

## 3. Distributed Locks, Leader Election & Consensus

### Distributed Locks (and the Fencing Token Trap!)
- **Basic Lock:** Redis `SET lock_key unique_val NX PX 10000` (atomic acquire + TTL so a crashed worker doesn't hold the lock forever). Always unlock via an atomic **Lua compare-and-delete script** (`if GET == unique_val then DEL`) so you never delete another worker's lock!
- **The Senior/Staff Traps:**
  1. **Async Redis Failover:** If the Redis primary dies before replicating the lock to its replica, the new primary grants the exact same lock to a second worker.
  2. **GC Pause / Lock Expiry:** Worker A acquires a 10s lock, pauses for 15s, lock expires, Worker B acquires lock and writes — then Worker A wakes up and overwrites Worker B!
- **Exact Fix (Fencing Tokens):** Use a consensus-backed lock service (**etcd / ZooKeeper**) that issues a monotonically increasing token (`token = 33`, then `34`). Storage rejects any write with a token older than the highest seen (`33 < 34`).

### Consensus & Leader Election (Raft / ZAB Intuition)
- **Why it exists:** Multiple nodes must agree on one leader or one ordered log even if some nodes crash.
- **How Raft works in 2 sentences:** Nodes run an odd-sized cluster (`3` or `5` nodes — tolerates `(N-1)/2` failures). A leader sends heartbeats; if a randomized election timeout fires without heartbeats, a follower increments its term and wins election by getting a **majority quorum** (`> N/2` votes) with an up-to-date log.
- **Used in production by:** **etcd** (Kubernetes control plane), **CockroachDB**, **TiKV** (*Raft*); **ZooKeeper** (*ZAB — ZooKeeper Atomic Broadcast, same consensus family*).

---

## 4. Distributed Unique ID Generation (Twitter Snowflake)

Auto-increment SQL `id` breaks when you shard across multiple databases. Use a **64-bit Snowflake ID** — time-sortable, fits in a `BIGINT`, and generates **~4 million IDs/sec per machine** with zero central DB coordination:

| Bit Allocation | Bits | Purpose |
| :--- | :--- | :--- |
| Sign bit | `1 bit` | Always `0` (positive integer) |
| Timestamp (ms since epoch) | `41 bits` | ~69 years of millisecond timestamps (naturally time-sortable!) |
| Datacenter + Machine ID | `10 bits` | Up to `1,024` unique worker nodes |
| Per-ms Sequence Counter | `12 bits` | Up to `4,096` IDs per millisecond per node |

> **Clock-Skew Trap:** If NTP steps a server's clock *backward*, Snowflake can generate duplicate or out-of-order IDs. Mitigate by refusing ID generation until the clock catches up (for small skew) or alerting/failing over the node.
> **Modern Alternative:** **`UUIDv7`** (time-ordered 128-bit UUID) when 16 bytes vs. 8 bytes is acceptable.

---

## 5. Reliability, Resilience & Observability

### Resilience Patterns
| Pattern | What It Does |
| :--- | :--- |
| **Timeouts** | Every network call MUST have a strict connect + read timeout (never wait forever). |
| **Exponential Backoff + Jitter** | Wait `100ms, 200ms, 400ms` + random jitter so 10,000 clients don't retry at the exact same millisecond. |
| **Circuit Breaker** | States: `Closed` (normal) -> `Open` (fail fast after error threshold) -> `Half-Open` (probe a configurable small batch to test recovery). |
| **Bulkheads** | Isolate thread pools / connection pools per downstream dependency so a slow email service cannot starve checkout threads. |
| **Backpressure & Load Shedding** | Use bounded queues and shed low-priority requests early (`503`) before queues grow unbounded and trigger OOM crashes; pair with Kubernetes **readiness vs. liveness** probes. |
| **Graceful Degradation** | If Recommendation Service is down, return cached "Top 20 Trending" instead of a `500 Error` page. |

### Observability & SLOs (Staff/Principal Wrap-Up Signal!)
- **3 Pillars:** **Metrics** (Prometheus/Datadog — *what* is broken), **Structured Logs** (*why* it broke), **Distributed Traces** (OpenTelemetry/Jaeger — *where* the latency is across microservices).
- **RED Method (for Services):** **R**ate (RPS), **E**rrors (% 5xx), **D**uration (**P95 / P99 latency** — never judge by average latency!).
- **SLI -> SLO -> SLA:**
  - **SLI (Indicator):** Measured metric (e.g., `99.94%` of requests return non-5xx; or `99.2%` complete `< 200ms`).
  - **SLO (Objective):** Internal target on that same SLI (e.g., `99.9%` availability = **`43.8 min/month`** error budget).
  - **SLA (Agreement):** Legal contract with customers + financial penalty if breached.

---

## 6. Multi-Region, Disaster Recovery & Zero-Downtime Migrations (Staff+ Essentials)

| Topic | Key Principal-Level Rules |
| :--- | :--- |
| **RPO vs. RTO** | **RPO (Recovery Point Objective):** Max acceptable data loss (e.g., `0` for payments, `5 min` for analytics). **RTO (Recovery Time Objective):** Max acceptable downtime to fail over. |
| **Active-Passive vs. Active-Active** | **Active-Passive:** Simpler consistency (1 primary region + warm standby); beware **DNS TTL failover lag**. **Active-Active:** Lowest global latency across regions, but requires conflict resolution (CRDTs / LWW) or home-region pinning (also satisfies **GDPR data residency**). |
| **Zero-Downtime DB Migrations (Expand-and-Contract)** | Never run a destructive `ALTER TABLE RENAME/DROP` on a live table! **1. Expand:** Add new column/table + dual-write. **2. Backfill:** Migrate old rows in throttled batches. **3. Switch reads** (canary/shadow verify). **4. Contract:** Drop old column after old code is gone. |
| **Safe Rollouts** | Use **Blue-Green** or **Canary** (`1% -> 10% -> 50% -> 100%`) deploys gated on automated P99 latency & error-rate rollback alarms. |

---

## 7. Real-World Industry Distributed Combos ("Use X Together With Y")

| Real-World Stack | Companies Using It | Why These Tools Pair Together | Trade-Off |
| :--- | :--- | :--- | :--- |
| **etcd (Raft) / ZooKeeper (ZAB) + Fencing Tokens + Storage Check** | **Kubernetes, Kafka (KRaft), HBase** | Guarantees **only 1 active leader** at a time and stops a slow/GC-paused old leader from corrupting storage after its lease expires. | Consensus quorum (`3` or `5` nodes) adds write latency and cannot exceed ~10k writes/s — use ONLY for metadata/locks, never bulk app data! |
| **Snowflake / UUIDv7 + Sharded DBs** | **Discord, Twitter/X, Instagram** | Generates globally unique, time-sortable IDs across 1,000+ servers with **zero central DB bottleneck**. | Snowflake requires monitoring NTP clock skew; UUIDv7 uses 16 bytes vs. 8 bytes (`BIGINT`). |
| **Timeouts + Retries (Jitter) + Circuit Breaker + Bulkheads + Fallback** | **Netflix, Amazon, Uber** | Prevents 1 slow downstream microservice (e.g., Reviews) from exhausting all threads and crashing the whole Checkout page. | Requires tuning thresholds carefully (too aggressive = false trips; too loose = cascading outage). |
| **Prometheus (Metrics) + OpenTelemetry (Traces) + SLO Error Budgets** | **Google SRE, Datadog, Cloudflare** | Metrics alert on P99/5xx spikes immediately; Traces pinpoint *which* microservice caused the delay; Error Budgets govern release velocity. | High-cardinality labels/traces can get expensive (fix: head/tail sampling at `1–5%` for healthy traffic, `100%` for errors). |
