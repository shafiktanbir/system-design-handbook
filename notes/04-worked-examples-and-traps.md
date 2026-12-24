# 04. Worked Examples & Personal Mistake Checklist

Use this chapter to drill the shortcuts until they are muscle memory and to catch the four classic BotE traps before they happen on a live whiteboard.

---

## Common Mistakes to Watch Out For

!> **Trap 1: Plugging READ volume into disk storage.**<br>Only **WRITES** consume disk storage. **READS** consume network egress / bandwidth and cache/DB read capacity — never disk!

!> **Trap 2: Stopping after calculating Write RPS.**<br>Always calculate **BOTH Write RPS and Read RPS**. Most consumer systems are 10:1 to 100:1 read-heavy; if you stop at writes, you will miss the real read bottleneck.

!> **Trap 3: Using a different formula for Reads.**<br>Remember: **Read RPS uses the exact same `Millions × 10` rule as Write RPS.** (`500M reads/day -> 5,000 avg read RPS`).

!> **Trap 4: Slipping an extra zero during Peak multiplication.**<br>Keep zeros steady when multiplying for Peak: multiply the front digits first, then copy the exact same zeros (`100 × 3 = 300`, **not** `3,000`).

---

## Worked Example A: Social Posts Service

**Given:**
- `50M posts/day` (writes)
- `2 KB` per post
- `4x` peak multiplier

### Step-by-Step Shortcut Calculation

| Metric | Shortcut Applied | Result |
| :--- | :--- | :--- |
| **Average Write RPS** | `50M/day -> 50 × 10` (stick one `0` on) | **`500 write RPS`** |
| **Peak Write RPS** | `500 × 4` -> front digits `5 × 4 = 20`, copy two zeros | **`2,000 peak write RPS`** |
| **Daily Storage (Writes only)** | `50M × 2 KB = (50 × 2) × (1M × 1 KB) = 100 × 1 GB` | **`100 GB/day`** |
| **Yearly Storage** | `100 GB/day -> 100 × 4 = 400 -> drop one zero` | **`40 TB/year`** |
| **Peak Ingress Bandwidth** | `2,000 peak write RPS × 2 KB = 4,000 KB/sec` | **`4 MB/sec`** |

### Architecture Decision Bucket
- `2,000 peak write RPS` sits inside a **Single SQL DB Primary** ceiling (`~1,000–5,000 writes/sec`), so writes do not strictly force sharding on day one.
- However, `40 TB/year` (`200 TB` logical / `~600 TB` raw with `3x` replication over 5 years) will exceed a single SQL node's comfortable storage ceiling -> plan for **horizontal partitioning / sharding** by `post_id` or `user_id` + time-based archiving.
- *(Note on Trap 2: No read volume was given here; in a live social-feed interview, always ask for the read-to-write ratio — typically `10:1` to `100:1` — to size your Redis cache too!)*

---

## Worked Example B: URL Shortener

**Given:**
- `10M writes/day` (new short URLs created)
- `500M reads/day` (redirects)
- `1 KB` per record
- `3x` peak multiplier

### Step-by-Step Shortcut Calculation

| Metric | Shortcut Applied | Result |
| :--- | :--- | :--- |
| **Average Write RPS** | `10M/day -> 10 × 10` | **`100 write RPS`** |
| **Peak Write RPS** | `100 × 3` -> front digits `1 × 3 = 3`, copy two zeros | **`300 peak write RPS`** |
| **Average Read RPS** | `500M/day -> 500 × 10` (same `Millions × 10` rule!) | **`5,000 read RPS`** |
| **Peak Read RPS** | `5,000 × 3` -> front digits `5 × 3 = 15`, copy three zeros | **`15,000 peak read RPS`** |
| **Daily Storage (WRITES ONLY!)** | `10M × 1 KB = 10 × 1 GB` *(ignore the 500M reads!)* | **`10 GB/day`** |
| **Yearly Storage** | `10 GB/day -> 10 × 4 = 40 -> drop one zero` | **`4 TB/year`** |
| **Peak Egress Bandwidth** | `15,000 peak read RPS × 1 KB = 15,000 KB/sec` | **`15 MB/sec`** |

### Architecture Decision Bucket
- **Writes (`300 peak write RPS`, `4 TB/year`):** Trivially handled by a **Single SQL DB Primary** (`1k–5k writes/sec`). No write sharding needed.
- **Reads (`15,000 peak read RPS`):** Too heavy to slam directly into a single SQL primary -> **Add a Redis Cache** (`50k–100k ops/sec` per node). A single Redis instance (with replica for HA) handles the read bottleneck effortlessly.

```mermaid
flowchart LR
    U["Users<br/>500M Reads/day<br/>10M Writes/day"]
    LB["Load Balancer<br/>+ Rate Limiter"]
    API["Stateless API<br/>Servers"]
    REDIS["Redis Cache<br/>Handles 15,000 Peak Read RPS<br/>(Single-node ceiling: 50k-100k)"]
    DB["Single SQL Primary<br/>Handles 300 Peak Write RPS<br/>(Ceiling: 1k-5k | 4 TB/year)"]

    U -->|"15,000 Peak Reads/s<br/>300 Peak Writes/s"| LB --> API
    API -->|"Hot Reads<br/>(Cache Hit)"| REDIS
    API -->|"Writes (300 RPS)<br/>& Cache Misses"| DB
```

---

## Self-Test Drills (No Calculator Allowed!)

Grab a blank piece of paper or do these purely in your head using the [Chapter 3 shortcuts](/notes/03-bote-mental-math.md), then expand the answer to check your work.

### Drill 1: Real-Time Chat Messaging System
- **Traffic:** `200M messages/day` written, `400M reads/day` (delivery + history fetches)
- **Payload Size:** `500 Bytes` (`0.5 KB`) per message
- **Peak Multiplier:** `5x`
- **Find:** Avg & Peak Write RPS, Avg & Peak Read RPS, Daily & Yearly Storage, Peak Ingress & Egress Bandwidth, and the Architecture Bucket decision.

<details>
<summary>Show Answer</summary>

| Metric | Shortcut Calculation | Result |
| :--- | :--- | :--- |
| **Avg Write RPS** | `200M × 10` | **`2,000 write RPS`** |
| **Peak Write RPS** | `2,000 × 5` (`2 × 5 = 10`, copy three zeros) | **`10,000 peak write RPS`** |
| **Avg Read RPS** | `400M × 10` | **`4,000 read RPS`** |
| **Peak Read RPS** | `4,000 × 5` (`4 × 5 = 20`, copy three zeros) | **`20,000 peak read RPS`** |
| **Daily Storage (Writes only)** | `200M × 0.5 KB = 100M × 1 KB` | **`100 GB/day`** |
| **Yearly Storage** | `100 GB/day -> 100 × 4 = 400 -> drop one zero` | **`40 TB/year`** |
| **Peak Ingress Bandwidth** | `10,000 write RPS × 0.5 KB = 5,000 KB/sec` | **`5 MB/sec`** |
| **Peak Egress Bandwidth** | `20,000 read RPS × 0.5 KB = 10,000 KB/sec` | **`10 MB/sec`** |

**Architecture Decision:** `10,000 peak write RPS` exceeds a single SQL primary (`1k–5k writes/sec`) -> use a horizontally sharded write store (e.g., Cassandra/ScyllaDB or sharded Postgres by `channel_id`) plus async message queues / WebSocket servers for real-time fan-out.

</details>

---

### Drill 2: Image Hosting & Social Feed Media
- **Traffic:** `5M image uploads/day`, `1B image views/day`
- **Payload Size:** `2 MB` per compressed image
- **Peak Multiplier:** `3x`
- **Find:** Avg & Peak Write RPS, Avg & Peak Read RPS, Daily & Yearly Storage, Peak Ingress & Egress Bandwidth, and the Architecture Bucket decision.

<details>
<summary>Show Answer</summary>

| Metric | Shortcut Calculation | Result |
| :--- | :--- | :--- |
| **Avg Write RPS** | `5M × 10` | **`50 write RPS`** |
| **Peak Write RPS** | `50 × 3` (`5 × 3 = 15`, copy one zero) | **`150 peak write RPS`** |
| **Avg Read RPS** | `1B × 10,000` | **`10,000 read RPS`** |
| **Peak Read RPS** | `10,000 × 3` (`1 × 3 = 3`, copy four zeros) | **`30,000 peak read RPS`** |
| **Daily Storage (Writes only)** | `5M × 2 MB = 10M × 1 MB` (`1M × 1 MB = 1 TB`) | **`10 TB/day`** |
| **Yearly Storage** | `10 TB/day × 400 days` | **`4,000 TB/year` (`4 PB/year`)** |
| **Peak Ingress Bandwidth** | `150 write RPS × 2 MB` | **`300 MB/sec`** |
| **Peak Egress Bandwidth** | `30,000 read RPS × 2 MB = 60,000 MB/sec` | **`60 GB/sec`** |

**Architecture Decision:** `150 peak write RPS` is tiny for a metadata SQL DB, but `10 TB/day` (`4 PB/year`) must live in **Object Storage (S3/GCS)**, never in a database. Most critically, **`60 GB/sec` peak egress** makes a **CDN mandatory** so origin servers don't melt.

</details>

---

### Drill 3: Flash-Sale E-Commerce Product Catalog
- **Traffic:** `2M order/inventory writes/day`, `800M product page reads/day`
- **Payload Size:** `5 KB` JSON payload
- **Peak Multiplier:** `10x` (flash sale!)
- **Find:** Avg & Peak Write RPS, Avg & Peak Read RPS, Daily & Yearly Storage, Peak Egress Bandwidth, and the Architecture Bucket decision.

<details>
<summary>Show Answer</summary>

| Metric | Shortcut Calculation | Result |
| :--- | :--- | :--- |
| **Avg Write RPS** | `2M × 10` | **`20 write RPS`** |
| **Peak Write RPS** | `20 × 10` (`2 × 1 = 2`, copy two zeros) | **`200 peak write RPS`** |
| **Avg Read RPS** | `800M × 10` | **`8,000 read RPS`** |
| **Peak Read RPS** | `8,000 × 10` (`8 × 1 = 8`, copy four zeros) | **`80,000 peak read RPS`** |
| **Daily Storage (Writes only)** | `2M × 5 KB = 10M × 1 KB` | **`10 GB/day`** |
| **Yearly Storage** | `10 GB/day -> 10 × 4 = 40 -> drop one zero` | **`4 TB/year`** |
| **Peak Egress Bandwidth** | `80,000 read RPS × 5 KB = 400,000 KB/sec` | **`400 MB/sec`** |

**Architecture Decision:** `200 peak write RPS` fits comfortably on a **Single SQL DB Primary** for *distinct* rows (preserving ACID transactions for inventory consistency!). **Flash-Sale Hot-Row Warning:** If all 200+ writes/sec race on the *same* hot SKU row, SQL row-level lock contention will still bottleneck — mitigate with a **virtual waiting room / queue**, short-TTL seat/stock holds, and optimistic locking (see [Chapter 09 Blueprint #6](/notes/09-faang-design-blueprints.md)). On the read side, `80,000 peak read RPS` sits right at the upper ceiling of a single Redis node (`50k–100k ops/sec`), so deploy a **multi-node Redis cluster + CDN** for product pages.

</details>
