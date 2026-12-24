# 02. Standard Industry Frameworks & Mnemonics

An interview framework keeps you from jumping straight into database schemas or rambling for 20 minutes on authentication. Pick one primary spine (default: **`R-C-A-D-S-F-T`**) and know the others so you can adapt to any interviewer's style.

---

## Primary Spine: `R-C-A-D-S-F-T`

> **Memory Sentence:** **"Really Clever Architects Design Systems For Trade-offs"**

| Letter | Step | What You Actually Do | Target Time (45m) |
| :--- | :--- | :--- | :--- |
| **R** | **Requirements** | Functional scope (3–5 core flows) + Non-functional targets (scale, latency, consistency vs. availability) | 5 min |
| **C** | **Capacity** | Fast BotE mental math: Write RPS, Read RPS, Daily/Yearly Storage, Peak Bandwidth -> Hardware Buckets | 4 min |
| **A** | **API & Architecture** | Define core endpoints/contracts, then draw the clean Stage 1 -> Stage N high-level diagram | 10 min |
| **D** | **Data Model** | Entities, primary keys, indexes, SQL vs. NoSQL choice, and access patterns | 6 min |
| **S** | **Scaling** | Walk the 5-stage ladder: LB/CDN, Redis cache, async queues, read replicas, sharding key | 8 min |
| **F** | **Failure Modes** | Single points of failure, retries, circuit breakers, DLQs, replication lag, hot partitions | 7 min |
| **T** | **Trade-offs** | Explicitly state what you gave up (e.g., eventual consistency for write throughput) and what you'd monitor | 5 min |

---

## Side-by-Side Comparison of Industry Frameworks

| Framework | Full Breakdown | Best Used For | Strengths | Watch Out For |
| :--- | :--- | :--- | :--- | :--- |
| **`R-C-A-D-S-F-T`** | **R**equirements, **C**apacity, **A**PI & Architecture, **D**ata Model, **S**caling, **F**ailure Modes, **T**rade-offs | **Default Backend / Staff+ interviews** | Explicitly forces Failure Modes and Trade-offs at the end (where Senior/Principal signals live) | Don't spend >5 min on Capacity; keep BotE to bucket-sorting |
| **`RESHADED`** | **R**equirements, **E**stimation, **S**torage schema, **H**igh-level design, **A**PIs, **D**etailed design, **E**valuation, **D**istinctive component / Deep dive | **Comprehensive 60-min system design loops** (Grokking / Educative style) | Separates Evaluation and the Distinctive Component (the 1–2 hard parts of the system) | Eight steps can feel rushed in a 45-min slot if you don't timebox |
| **`PEDALS`** | **P**rocess requirements, **E**stimate, **D**esign service, **A**rticulate data model, **L**ist components, **S**cale | **Structured mid-to-senior backend loops** (Lewis Lin style) | Clean, linear flow from requirements -> data model -> scaling | Easy to forget explicit Failure Modes and Trade-offs unless appended |
| **`RADIO`** | **R**equirements, **A**rchitecture, **D**ata model, **I**nterface (API/props/events), **O**ptimizations | **Frontend / Full-Stack UI System Design** (GreatFrontEnd style) | Tailored for client state, rendering, virtualization, caching, and accessibility | Not meant for distributed backend storage/sharding interviews |
| **Alex Xu's 4-Step Framework** | 1. **Scope** (Understand problem & establish design scope) -> 2. **High-Level Design** (Propose & get buy-in) -> 3. **Deep Dive** (Design critical components) -> 4. **Wrap Up** (Bottlenecks, monitoring, next steps) | **Fast-paced interviews & executive whiteboard sessions** | Simple 4-phase rhythm; explicitly reminds you to **get interviewer buy-in** before deep-diving | Broad phases mean you must remember to cover APIs, Data Model, and BotE inside Phases 1–2 |

---

## How to Combine Them Effortlessly

- Use **Alex Xu's 4-Step rhythm** as your *conversation pacing* (check in with the interviewer after Scope and after High-Level Design).
- Use **`R-C-A-D-S-F-T`** as your *internal checklist* so you never forget Capacity, Failure Modes, or Trade-offs.
- Switch to **`RADIO`** immediately if the prompt is a Frontend System Design question (e.g., News Feed UI, Autocomplete, Collaborative Editor).
