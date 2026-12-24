# 10. Interview Leveling & Survival Guide (Junior to Staff+)

> **The Secret of System Design Interviews:** There is no single "right" diagram. Interviewers grade **how you think under ambiguity**, **whether you justify every component with numbers**, and **whether you proactively call out failure modes and trade-offs**.

---

## 1. What FAANG / MAANG Expects at Every Engineering Level

```mermaid
flowchart TD
    L3["Junior (L3 / E3)<br/>Clean single-service design, REST API + SQL schema, knows LB & Cache"]
    L4["Mid-Level (L4 / E4)<br/>Full RESHADED flow, solid BotE math, Redis + Queue + Read Replicas"]
    L5["Senior (L5 / E5)<br/>Leads the room, Sharding, CAP/PACELC, Failure Modes, Quantified Trade-offs"]
    L6["Staff / Principal (L6+)<br/>Multi-region & RPO/RTO, Zero-Downtime Migrations, SLOs, Cost & Org Trade-offs"]

    L3 --> L4 --> L5 --> L6
```

| Level | Primary Focus | What Gets You "Strong Hire" |
| :--- | :--- | :--- |
| **Junior (L3 / E3)** | Correctness & clean fundamentals | Clear REST APIs, normalized SQL tables, basic pagination/indexing, understands why we add a Load Balancer & Redis cache. |
| **Mid-Level (L4 / E4)** | End-to-end scalable architecture | Uses `RESHADED` smoothly, executes BotE math cleanly, knows Cache-Aside, Read Replicas, Message Queues, and basic failure recovery. |
| **Senior (L5 / E5)** | **Ownership, Bottlenecks & Trade-offs** | **Leads the conversation** without needing prompts; identifies the exact bottleneck from BotE numbers; handles hot keys, idempotency, replication lag, and CAP trade-offs explicitly. |
| **Staff / Principal (L6 / E6+)** | **Systemic Risk, Cost & Evolution** | Designs for graceful degradation, zero-downtime migrations, multi-region failover, observability/SLOs, build-vs-buy, and defends *why NOT* to over-engineer on day one. |

---

## 2. Minute-by-Minute 45-Minute Execution Script

Use **`RESHADED`** with these exact verbal transitions so the interviewer feels you are calm and in command:

1. **Min 0–5 (`R` — Requirements):**
   - *"Before drawing anything, let's align on scope. I'll focus on 3 core user flows: [X, Y, Z]. Are we optimizing for strong consistency or high availability & low latency here?"*
2. **Min 5–9 (`E` — Estimation / BotE):**
   - *"Let's do 2 minutes of bucket-sorting math so we only add boxes we actually need."* (Run `M/day × 10` for both Read & Write RPS, `WRITES ONLY` for Storage, Peak Bandwidth -> check SQL vs. Redis ceilings.)
3. **Min 9–14 (`S` — Storage Schema & `A` — APIs):**
   - Write 2–3 core endpoints (`POST`, `GET` with cursor pagination) and 2–3 core tables/entities with primary key + composite index.
4. **Min 14–22 (`H` — High-Level Design):**
   - Start with Stage 1 (`Client -> LB -> API -> DB`), then add ONLY the boxes justified by your BotE numbers.
   - **Check-in phrase:** *"Does this high-level flow look good, or is there a specific area you'd like me to deep-dive first?"*
5. **Min 22–35 (`D` — Detailed Design & `D` — Distinctive Deep Dive):**
   - Walk the 1–2 hardest bottlenecks (e.g., celebrity fan-out, seat locking, cache stampede, sharding key + hot partition mitigation).
6. **Min 35–45 (`E` — Evaluation: Failures, Trade-offs & Observability):**
   - *"Let's break my own design — here are the top 3 failure modes, how we recover, what we traded off, and the P99/SLO metrics we'd alert on."*

---

## 3. High-Leverage Clarifying Questions (First 5 Minutes)

Pick 3–4 of these — never ask all 10:
1. **Scale:** *"Roughly how many DAU / daily writes & reads should we design for?"*
2. **Read vs. Write Ratio:** *"Is this system heavily read-dominant (like 100:1) or write-heavy?"*
3. **Consistency vs. Latency:** *"Can a user tolerate 1–2 seconds of eventual consistency, or do we need strict ACID?"*
4. **Data Retention:** *"How long must we keep historical data (e.g., 5 years), and is there media/blob storage?"*
5. **Global vs. Regional:** *"Are users concentrated in one region or global (needing CDN / multi-region)?"*

---

## 4. Red Flags vs. Green Flags

| Red Flags (Fail Signals) | Green Flags (Strong Hire Signals) |
| :--- | :--- |
| Jumping straight into drawing Kafka + Kubernetes on minute 1 without asking requirements | Clarifying scope and non-functional constraints before drawing a single box |
| Doing exact calculator math (`86,400`, `1,024`) and wasting 12 minutes on BotE | Fast base-10 bucket-sorting math in 3 minutes that directly drives architecture choices |
| Plugging Read volume into Disk Storage or forgetting Read RPS | Separating Write RPS (disk + DB primary) from Read RPS (cache + egress bandwidth) |
| Saying *"We'll just shard PostgreSQL"* with zero bottleneck justification | Following the Golden Rule: *"Never add a box without a bottleneck"* |
| Going silent when stuck or defending a flawed design rigidly | Thinking out loud, acknowledging trade-offs, and pivoting smoothly on interviewer hints |
| Ending right after the happy-path diagram | Proactively breaking your own design (SPOFs, hot keys, lag, DLQs, P99 monitoring) |

---

## 5. Recovery Phrases & 10-Minute Triage Rule

- **Need 15 seconds to think:** *"That's a great edge case — let me take 15 seconds to think through the write path and consistency impact."*
- **Don't remember a specific tool name:** *"I'd use a consensus-backed store like etcd (Raft) or ZooKeeper (ZAB) here — the key property we need is linearizable leader election with fencing tokens."*
- **Interviewer spots a flaw in your design:** *"Great catch — that single shard would definitely become a hot partition under celebrity traffic. Let's fix it by..."*
- **Only 10 Minutes Left? (Triage Rule):** Stop drawing new boxes immediately! Spend 5 minutes breaking your own design (top 2 failure modes + hot keys/lag) and 5 minutes stating explicit trade-offs + P99/SLO alerts.

---

## 6. 15-Minute Pre-Interview Warmup Checklist

Right before your interview starts, glance at these 5 things:
- [ ] **Spine:** [`RESHADED`](/notes/02-interview-frameworks.md) (Requirements, Estimation, Storage, High-level, APIs, Detailed, Evaluation, Distinctive deep dive).
- [ ] **Constants:** `1 day = 100k sec`, `1 year = 400 days`, `Peak = 3x–5x` (`10x` flash) — [Chapter 03](/notes/03-bote-mental-math.md).
- [ ] **Shortcuts:** `M/day × 10 = Avg RPS`, `1M × 1 KB = 1 GB`, `GB/day × 4 / 10 = TB/year`, `MB/s × 10 ≈ Mbps`.
- [ ] **Ceilings:** Single SQL Primary `~1k–5k writes/sec`; Single Redis `~50k–100k ops/sec`.
- [ ] **Mindset:** Lead the room, justify every box with numbers, and break your own design at the end ([Chapter 08](/notes/08-distributed-systems-and-reliability.md) & [Chapter 09](/notes/09-faang-design-blueprints.md)).
