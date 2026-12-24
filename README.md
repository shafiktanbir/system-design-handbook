# System Design & BotE Mental Math Handbook

A fast, searchable personal reference for **Principal-level System Design** and **zero-calculator Back-of-the-Envelope (BotE)** estimation.

> **Core Mindset:** System design is managing trade-offs when resources are finite and components inevitably fail. Never add a box without a bottleneck.

---

## 30-Second Interview Cheat Sheet

| Category | Rule / Shortcut | Instant Example |
| :--- | :--- | :--- |
| **Golden Rule** | Never add a box without a bottleneck | DB -> LB/CDN -> Cache -> Queue -> Read Replicas -> Sharding |
| **Interview Structure** | **`RESHADED`** *(Industry Standard)* | **R**equirements, **E**stimation, **S**torage, **H**igh-level, **A**PIs, **D**etailed design, **E**valuation, **D**istinctive deep dive |
| **Unit Blocks (No Zero Counting)** | `K` = 3 zeros · `M` = 6 zeros (`10 Lakh`) · `B` = 9 zeros (`100 Crore`) | Read number + unit block directly; never count zeros one by one |
| **Rounding Constants** | `1 day = 100,000 sec` (`10^5`) · `1 year = 400 days` · `Peak = 3x–5x` (`10x` flash) | Never divide by `86,400`; always use base 10 (`1,000`, not `1,024`) |
| **Average RPS (Reads & Writes)** | `1M/day = 10 RPS` (`Millions × 10`) · `1B/day = 10,000 RPS` (`Billions × 10,000`) | `1M -> 10` · `20M -> 200` · `500M -> 5,000` · `1B -> 10,000 RPS` |
| **Peak RPS** | `Avg RPS x Peak Multiplier` (multiply front digits, copy exact zeros) | `100 x 3 = 300` (never `3,000`) |
| **Storage Pairing** | `1M x 1 B = 1 MB` · `1M x 1 KB = 1 GB` · `1M x 1 MB = 1 TB` · `1B x 1 KB = 1 TB` | `50M x 2 KB = 100 GB/day` (WRITES only!) |
| **Yearly Storage** | `GB/day -> TB/year`: multiply by `4`, drop one zero (`x 4 / 10`) | `10 GB/day -> 10 x 4 = 40 -> 4 TB/year` |
| **Peak Bandwidth** | `Peak RPS x Item Size` | `2,000 RPS x 2 KB = 4 MB/sec` |
| **Hardware Buckets** | Single SQL Primary: `~1k–5k writes/sec` · Single Redis: `~50k–100k ops/sec` | Exceeds bucket -> add cache, queue, replicas, or shard |

---

## Instant Unit-Pairing Anchors (Zero-Thinking Lookups)

| Daily Traffic -> Avg RPS | Count × Size -> Storage | RPS × Size -> Bandwidth | Daily -> Yearly Storage (`× 4 / 10`) |
| :--- | :--- | :--- | :--- |
| `100K/day = 1 RPS` | `1K × 1 KB = 1 MB` | `1K RPS × 1 B = 1 KB/s` | `1 GB/day = 0.4 TB/yr` (`400 GB/yr`) |
| **`1M/day = 10 RPS`** | `1K × 1 MB = 1 GB` | **`1K RPS × 1 KB = 1 MB/s`** | **`10 GB/day = 4 TB/yr`** |
| `10M/day = 100 RPS` | `1M × 1 B = 1 MB` | **`1K RPS × 1 MB = 1 GB/s`** | `100 GB/day = 40 TB/yr` |
| `100M/day = 1,000 RPS` | **`1M × 1 KB = 1 GB`** | `1M RPS × 1 KB = 1 GB/s` | `1 TB/day = 400 TB/yr` |
| **`1B/day = 10,000 RPS`** | **`1M × 1 MB = 1 TB`** | `1 MB/s × 8 ≈ 10 Mbps` *(w/ overhead)* | `2.5 TB/day = 1 PB/yr` |
| `10B/day = 100,000 RPS` | **`1B × 1 KB = 1 TB`** | `1 GB/s × 8 ≈ 10 Gbps` *(w/ overhead)* | `10 TB/day = 4 PB/yr` |

---

## Reading Roadmap (Beginner -> Senior -> FAANG / MAANG)

- **Beginner / Junior (L3–L4):** Read Chapters **01 -> 05 -> 06 -> 07 -> 02 -> 03 -> 04 -> 10** (master the building blocks + BotE math + `RESHADED` flow).
- **Senior / Staff+ (L5–L6+):** Drill Chapters **03 -> 04 -> 08 -> 09 -> 10** (master failure modes, PACELC, fencing tokens, hybrid fan-out, payment ledgers, and leading the room).
- **15-Minute Pre-Interview Refresh:** Skim the **30-Second Cheat Sheet** above + **[Chapter 10 Warmup Checklist](/notes/10-interview-leveling-and-survival-guide.md)**.

---

## Complete Handbook Chapters

### Part 1: Mindset, Structure & Mental Math
1. **[01. Core System Design Fundamentals](/notes/01-core-fundamentals.md)** — The 4 Pillars, CAP trade-offs, Golden Rule, and 5-stage bottleneck progression.
2. **[02. Standard Industry Frameworks & Mnemonics](/notes/02-interview-frameworks.md)** — `RESHADED` primary spine + comparison with Alex Xu, `PEDALS`, `RADIO`, and `R-C-A-D-S-F-T`.
3. **[03. Back-of-the-Envelope (BotE) Mental Math System](/notes/03-bote-mental-math.md)** — 3-Zero Blocks (Lakh/Crore to K/M/B), No-Zero RPS shortcuts, Storage Pairings, and Hardware Ceilings.
4. **[04. Worked Examples & Personal Mistake Checklist](/notes/04-worked-examples-and-traps.md)** — 4 BotE traps, Social Posts & URL Shortener walkthroughs, and 3 self-test drills.

### Part 2: Core Building Blocks (Junior -> Senior)
5. **[05. Networking, APIs & Edge Layer](/notes/05-networking-apis-and-edge.md)** — DNS, CDN, L4 vs. L7 Load Balancers, API Gateway, REST/GraphQL/gRPC, SSE vs. WebSockets, and Rate Limiting algorithms.
6. **[06. Databases, Indexing & Storage Scaling](/notes/06-databases-and-storage.md)** — SQL vs. NoSQL decision tree, B-Tree vs. LSM-Tree, Composite/Covering Indexes, Replication Lag, Consistent Hashing, and Hot Keys.
7. **[07. Caching, Queues & Event-Driven Systems](/notes/07-caching-and-async-systems.md)** — Cache-Aside/Write-Through/Write-Back, Stampede/Penetration/Avalanche fixes, SQS vs. Kafka, Idempotency Keys, Outbox, Saga & DLQs.

### Part 3: Distributed Systems & FAANG Blueprints (Senior -> Principal)
8. **[08. Distributed Systems, Consistency & Reliability](/notes/08-distributed-systems-and-reliability.md)** — PACELC, Consistency spectrum, Distributed Locks & Fencing Tokens, Raft consensus, Snowflake IDs, Circuit Breakers, Bulkheads & SLOs.
9. **[09. Top 6 FAANG / MAANG Design Blueprints](/notes/09-faang-design-blueprints.md)** — URL Shortener, Distributed Rate Limiter, Hybrid News Feed, Real-Time Chat, Double-Entry Payment System, and Flash-Sale Ticket Booking.

### Part 4: Interview Execution & Leveling
10. **[10. Interview Leveling & Survival Guide](/notes/10-interview-leveling-and-survival-guide.md)** — Junior (L3) to Staff+ (L6+) expectations, 45-minute verbal script, clarifying questions, Red/Green flags, and recovery phrases.
