# 00. Start Here: Absolute Beginner's Visual Guide

> **Zero Prior Knowledge Needed!** If words like *Load Balancer*, *Redis*, *Sharding*, *Replication*, or *RPS* sound intimidating, read this 5-minute chapter first. Everything in System Design is just **common sense from everyday life** applied to computers.

---

## 1. What Happens When You Open an App? (The Restaurant Story)

Imagine you tap a photo on **Instagram** or order food on **Uber Eats**. Behind the scenes, your app works just like a **busy restaurant**:

```mermaid
flowchart TD
    U["1. Client (Your Phone)<br/>Customer placing an order"]
    DNS["2. DNS (Phonebook)<br/>Looks up the restaurant's street address (IP)"]
    CDN["3. CDN (Local Franchise)<br/>Serves photos/videos from a branch in your city"]
    LB["4. Load Balancer (Host)<br/>Sends you to whichever chef is currently free"]
    API["5. API Server (Chef)<br/>Processes your request & runs app logic"]
    CACHE["6. Cache / Redis (Front Counter)<br/>Instant grab-and-go for the 10 most popular dishes"]
    DB["7. Database (Kitchen Pantry)<br/>Permanent storage where every recipe & order is saved"]
    Q["8. Message Queue (Order Ticket Rail)<br/>Slow tasks (emails, video edits) handled in the background"]

    U -->|"Find address"| DNS
    U -->|"Photos / Videos"| CDN
    U -->|"App Requests"| LB --> API
    API -->|"Check fast counter first"| CACHE
    API -->|"Read / Save permanently"| DB
    API -->|"Drop slow job & reply fast"| Q
```

---

## 2. The 12 Core System Design Words — Explained Simply

| Engineering Term | Everyday Real-Life Analogy | Why We Actually Use It |
| :--- | :--- | :--- |
| **Client** | Customer at a restaurant | The phone app or browser sending requests |
| **API Server** | Chef cooking your order | Runs your business logic (login, checkout, feed) |
| **Database (DB)** | The permanent Kitchen Pantry / Ledger | Safely stores data on disk so it isn't lost on restart |
| **Database Index** | **Table of Contents** in a 1,000-page textbook | Jumps straight to page 742 instead of flipping every page one by one |
| **Load Balancer (LB)** | Restaurant Host at the front door | Spreads customers evenly across 10 chefs so 1 chef doesn't faint |
| **Cache (Redis)** | Pre-cooked popular dishes on the front counter | Serves hot data from **RAM** (`< 1ms`) instead of slow disk (`20ms`) |
| **CDN** | Local franchise kitchens in every city | Serves heavy images/videos near the user so your main server doesn't melt |
| **Message Queue** | Order ticket rail in a pizza shop | Waiter takes your ticket (`202 Accepted`) and serves the next table while pizza bakes in the background |
| **Rate Limiter** | Bouncer at a club door | Blocks bots/spammers from flooding your servers (`HTTP 429`) |
| **Circuit Breaker** | Electrical fuse box in your house | Cuts off a broken downstream service quickly so it doesn't burn down the whole app |
| **Replication** | **Photocopying** your notebook | Keeps backup copies so you survive crashes AND 10 friends can read at once |
| **Sharding** | **Splitting** a giant phonebook into `A–M` & `N–Z` | Splits massive data across multiple DBs when 1 machine runs out of disk or write speed |

---

## 3. Replication vs. Sharding (The #1 Concept Beginners Mix Up!)

Almost every beginner confuses **Replication** and **Sharding**. Never mix them up again — look at the difference:

```mermaid
flowchart TD
    subgraph REP["REPLICATION = Photocopying the Same Book"]
        direction TB
        P["Primary DB (Master)<br/>100% of Data (A-Z)<br/>Handles ALL Writes"]
        R1["Read Replica 1<br/>100% Copy (A-Z)<br/>Handles Reads"]
        R2["Read Replica 2<br/>100% Copy (A-Z)<br/>Handles Reads"]
        P -->|"Copies every write"| R1
        P -->|"Copies every write"| R2
    end

    subgraph SHARD["SHARDING = Splitting One Giant Book into Parts"]
        direction TB
        RT["Router / Shard Key<br/>(e.g., by User ID)"]
        S1["Shard 1<br/>Only Users A - M<br/>(50% of data & writes)"]
        S2["Shard 2<br/>Only Users N - Z<br/>(50% of data & writes)"]
        RT -->|"Users A-M"| S1
        RT -->|"Users N-Z"| S2
    end
```

### Why We Use Replication ("Photocopying")
1. **Survive Crashes (High Availability):** If your Primary DB hardware catches fire at 3 AM, Read Replica 1 gets promoted to Primary so your app stays online.
2. **Scale Reads:** If 10,000 users are reading products at once, 1 database gets overwhelmed — add 3 Read Replicas so readers spread across 3 copies!
3. **What Replication CANNOT Fix:** Every new write still has to hit the **1 Primary** AND be copied to every replica. If you have too many **writes/sec** (`> 1k–5k`) or too much data for 1 disk, Replication won't save you.

### Why We Use Sharding ("Splitting the Phonebook")
1. **Scale Writes:** Splitting users into Shard 1 (`A–M`) and Shard 2 (`N–Z`) **doubles** your write capacity because two independent primaries accept writes in parallel.
2. **Scale Massive Storage:** When your data reaches `20 TB+` and cannot fit comfortably on one machine, splitting it across 10 shards means each machine only holds `2 TB`.
3. **Why Engineers Do Sharding LAST:** Once data is split across separate machines, SQL `JOIN`s across shards become slow and painful, and moving data later is complex. Always exhaust **Indexes -> Cache -> Read Replicas** first!

| Question | Replication | Sharding |
| :--- | :--- | :--- |
| **Simple Analogy** | Photocopying a notebook | Splitting a giant phonebook into `A–M` and `N–Z` |
| **What does each DB hold?** | **100%** of the exact same data | Only a **slice** (e.g., 25%) of the data |
| **Main Problem It Solves** | **Crash recovery** & **too many Reads** | **Too many Writes** & **disk storage ceiling** |
| **Complexity** | Easy (built into Postgres/MySQL/AWS RDS) | Hard (do this **last**, only when numbers force it) |

---

## 4. Plain-English Performance Metrics (No Scary Math)

| Metric | Everyday Meaning | Example |
| :--- | :--- | :--- |
| **RPS / QPS** | **Requests Per Second** — how many customers walk through the door every second | `500 RPS` = 500 requests hitting your server every second |
| **Latency** | How long **one single customer** waits for their food | `50 ms` = super snappy; `2,000 ms` (2 sec) = feels slow |
| **Throughput** | Total meals the **entire kitchen** finishes per second | Higher throughput = more chefs (servers) working in parallel |
| **INgress / Egress** | **IN**gress = data coming **IN** (uploads) · **E**gress = data **E**xiting **OUT** (downloads) | Uploading a `5 MB` photo = INgress; watching a video = Egress |
| **Availability (`99.9%`)** | How often your shop is open and working | `99.9%` ("three nines") = max `~44 minutes` of downtime per month |

---

## 5. How to Study This Handbook (Start Simple -> Go FAANG-Deep)

Don't try to memorize all 10 chapters in one sitting! Follow this **3-Pass Loop**:

1. **Pass 1 — Build Core Intuition (Beginner / Junior):**
   - Read **[00. Start Here](/notes/00-start-here-for-beginners.md)** -> **[01. Core Fundamentals](/notes/01-core-fundamentals.md)** -> **[05. Networking & Edge](/notes/05-networking-apis-and-edge.md)** -> **[06. Databases](/notes/06-databases-and-storage.md)** -> **[07. Caching & Queues](/notes/07-caching-and-async-systems.md)**.
   - *Goal:* Understand **what each box does** and **why it exists**.
2. **Pass 2 — Master Mental Math & Interview Flow (Mid-Level):**
   - Read **[02. Interview Frameworks (`RESHADED`)](/notes/02-interview-frameworks.md)** -> **[03. BotE Mental Math](/notes/03-bote-mental-math.md)** -> **[04. Worked Examples & 9 Drills](/notes/04-worked-examples-and-traps.md)**.
   - *Goal:* Practice **2 drills a day without a calculator** until turning daily traffic into architecture boxes feels automatic.
3. **Pass 3 — Distributed Mastery & Mock Interviews (Senior -> FAANG):**
   - Read **[08. Distributed Systems & Reliability](/notes/08-distributed-systems-and-reliability.md)** -> **[09. Top 6 FAANG Blueprints](/notes/09-faang-design-blueprints.md)** -> **[10. Leveling & Survival Guide](/notes/10-interview-leveling-and-survival-guide.md)**.
   - *Goal:* Pick one prompt (e.g., URL Shortener or Chat), set a 45-minute timer, and talk through `RESHADED` out loud!

---

## 6. Push Yourself Further (Where to Research Next)

Once you've mastered this handbook, deepen your real-world engineering judgment with these gold-standard resources:
- **Books:** *Designing Data-Intensive Applications (DDIA)* by Martin Kleppmann (the bible of distributed systems) & *System Design Interview Vol. 1 & 2* by Alex Xu.
- **Real Engineering Blogs:** Read post-mortems and architecture deep dives from **Netflix TechBlog**, **Uber Engineering**, **Stripe Engineering**, **Discord Blog**, and **Cloudflare Blog**.
- **Hands-On Practice:** Spin up a local Docker Compose stack with **Nginx + Node/Go API + Redis + PostgreSQL**, load-test it with `k6`, and watch latency drop 10x when you add an index or Redis cache!
