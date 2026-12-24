# 02. Standard Industry Frameworks & Mnemonics

An interview framework keeps you from jumping straight into database schemas or rambling for 20 minutes on authentication. Use **`RESHADED`** as your primary, industry-standard, pronounceable spine, and know the other standard frameworks so you can adapt to any interviewer's style.

---

## Primary Industry-Standard Spine: `RESHADED`

> **Why `RESHADED`?** It is the most widely recognized, pronounceable (*"re-shaded"*) system design interview framework — it naturally covers BotE Estimation, Failure Evaluation, and the Deep Dive without awkward letter strings.

```mermaid
flowchart TD
    subgraph P1["First Half: Scope, Numbers & Core Architecture (22 min)"]
        direction LR
        R["1. R - Requirements<br/>(5 min)<br/>Scope & CAP choice"]
        E["2. E - Estimation<br/>(4 min)<br/>BotE RPS & Storage"]
        S["3. S - Storage Schema<br/>(5 min)<br/>Entities & Indexes"]
        H["4. H - High-Level Design<br/>(8 min)<br/>Core boxes & buy-in"]
        R --> E --> S --> H
    end

    subgraph P2["Second Half: APIs, Scaling, Failures & Deep Dive (23 min)"]
        direction LR
        A["5. A - APIs<br/>(4 min)<br/>REST / gRPC contracts"]
        D1["6. D - Detailed Design<br/>(8 min)<br/>5-stage scaling"]
        EV["7. E - Evaluation<br/>(6 min)<br/>Failures & Trade-offs"]
        D2["8. D - Distinctive Deep Dive<br/>(5 min)<br/>1-2 hardest bottlenecks"]
        A --> D1 --> EV --> D2
    end

    P1 --> P2
```

| Letter | Step | What You Actually Do | Target Time (45m) |
| :--- | :--- | :--- | :--- |
| **R** | **Requirements** | Functional scope (3–5 core flows) + Non-functional targets (scale, latency, consistency vs. availability) | 5 min |
| **E** | **Estimation** | Fast BotE mental math: Write RPS, Read RPS, Daily/Yearly Storage, Peak Bandwidth -> Hardware Buckets | 4 min |
| **S** | **Storage Schema** | Entities, primary keys, indexes, SQL vs. NoSQL choice, and access patterns | 5 min |
| **H** | **High-Level Design** | Draw the clean Stage 1 -> Stage N architecture diagram and get interviewer buy-in | 8 min |
| **A** | **APIs** | Define core endpoints/contracts (`POST /v1/...`, `GET /v1/...`, pagination, idempotency keys) | 4 min |
| **D** | **Detailed Design** | Walk the 5-stage ladder: LB/CDN, Redis cache, async queues, read replicas, sharding key | 8 min |
| **E** | **Evaluation** | Failure modes (SPOFs, retries, circuit breakers, DLQs, lag) + explicit Trade-offs | 6 min |
| **D** | **Distinctive Component** | Deep-dive into the 1–2 hardest parts unique to this system (e.g., feed fan-out, rate limiter, geo-index) | 5 min |

---

## Side-by-Side Comparison of Industry Frameworks

| Framework | Full Breakdown | Best Used For | Strengths | Watch Out For |
| :--- | :--- | :--- | :--- | :--- |
| **`RESHADED`** *(Primary)* | **R**equirements, **E**stimation, **S**torage schema, **H**igh-level design, **A**PIs, **D**etailed design, **E**valuation, **D**istinctive component / Deep dive | **Default Backend / Staff+ interviews** (Grokking / Educative standard) | Pronounceable, industry-standard, and explicitly reserves time for Evaluation (Failures/Trade-offs) + Deep Dive | Timebox early steps so you still have 10+ minutes for Evaluation & Deep Dive |
| **Alex Xu's 4-Step Framework** | 1. **Scope** (Understand problem & establish design scope) -> 2. **High-Level Design** (Propose & get buy-in) -> 3. **Deep Dive** (Design critical components) -> 4. **Wrap Up** (Bottlenecks, monitoring, next steps) | **Fast-paced 45-min interviews & executive whiteboard sessions** | Simple 4-phase rhythm; explicitly reminds you to **get interviewer buy-in** before deep-diving | Broad phases mean you must remember to cover APIs, Data Model, and BotE inside Phases 1–2 |
| **`PEDALS`** | **P**rocess requirements, **E**stimate, **D**esign service, **A**rticulate data model, **L**ist components, **S**cale | **Structured mid-to-senior backend loops** (Lewis Lin style) | Easy to say ("pedals"), clean linear flow from requirements -> data model -> scaling | Easy to forget explicit Failure Modes and Trade-offs unless appended at the end |
| **`RADIO`** | **R**equirements, **A**rchitecture, **D**ata model, **I**nterface (API/props/events), **O**ptimizations | **Frontend / Full-Stack UI System Design** (GreatFrontEnd standard) | Tailored for client state, rendering, virtualization, caching, and accessibility | Not meant for distributed backend storage/sharding interviews |
| **`R-C-A-D-S-F-T`** | **R**equirements, **C**apacity, **A**PI & Architecture, **D**ata Model, **S**caling, **F**ailure Modes, **T**rade-offs (*"Really Clever Architects Design Systems For Trade-offs"*) | **Checklist reference for Staff+ failure/trade-off rigor** | Forces Failure Modes and Trade-offs as dedicated final steps | Harder to pronounce than `RESHADED` or `PEDALS` |

---

## How to Combine Them Effortlessly

- Use **Alex Xu's 4-Step rhythm** as your *conversation pacing* (check in with the interviewer after Scope and after High-Level Design).
- Use **`RESHADED`** as your *internal spine* so you never skip Estimation, Evaluation (Failure Modes & Trade-offs), or the Distinctive Deep Dive. *(In live 45-min interviews, it is completely natural to sketch `S` & `A` together right before `H`, and finish with `E` Evaluation at the end — see the [45-Minute Execution Script](/notes/10-interview-leveling-and-survival-guide.md).)*
- Switch to **`RADIO`** immediately if the prompt is a Frontend System Design question (e.g., News Feed UI, Autocomplete, Collaborative Editor).
