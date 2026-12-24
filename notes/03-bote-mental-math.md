# 03. Back-of-the-Envelope (BotE) Mental Math System

> **Core Philosophy:** BotE is **NOT** exact math — it is a **bucket-sorting test** to pick architecture components.
> - **Never** use a calculator.
> - **Never** divide by `86,400`.
> - **Round aggressively to base 10** (`1,000`, not `1,024`).

If your math lands at `2,000 RPS` vs. `2,314 RPS`, your architecture decision is 100% identical. Speed and zero-error order-of-magnitude accuracy beat false precision every time.

---

## 1. Stopping Zero-Counting Confusion (3-Zero Blocks)

If you grew up switching between **South Asian Lakh/Crore** and **Western K/M/B**, counting zeros one by one under interview pressure causes instant 10x errors. Lock in **3-Zero Blocks**:

| Unit Block | Zeros | Standard Number | South Asian Equivalent |
| :--- | :--- | :--- | :--- |
| **1 Thousand (`K`)** | **3 zeros** | `1,000` | `1 Thousand` |
| **1 Million (`M`)** | **6 zeros** | `1,000,000` | **`10 Lakh`** |
| **1 Billion (`B`)** | **9 zeros** | `1,000,000,000` | **`100 Crore`** |

> **Rule:** Never count zeros one by one. Read the **number + unit block** directly (e.g., say `"50 Million"`, never `"five followed by seven zeros"`).

---

## 2. Non-Negotiable Rounding Constants

Memorize these three constants and never deviate:

| Constant | Exact Value (Ignore!) | BotE Value (Always Use) | Why |
| :--- | :--- | :--- | :--- |
| **Seconds per day** | ~~86,400~~ | **`100,000 seconds` (`10^5`)** | Turns daily volume into RPS by dropping 5 zeros *(~14% conservative underestimate, absorbed by `3x–5x` peak)* |
| **Days per year** | ~~365~~ | **`400 days`** | Clean multiplier with built-in ~10% safety headroom |
| **Peak multiplier** | varies | **`3x–5x average`** (**`10x`** for flash sales / breaking news) | Systems fail at peak, not at 24-hour average |

---

## 3. The No-Zero RPS Shortcut (Reads AND Writes)

This shortcut works **identically for BOTH Reads and Writes**.

> **Why `× 10` works (you do NOT divide by `100,000` AND multiply by `10`!):**
> `1 Million` has **6 zeros** (`1,000,000`) and `1 Day` has **5 zeros** (`100,000` sec).
> When you divide `1,000,000 ÷ 100,000`, **5 zeros cancel out**, leaving **`10`**!
>
> ```text
> 50,000,000 ÷ 100,000  =  50 × (1,000,000 ÷ 100,000)  =  50 × 10  =  500 RPS
> ```
>
> **Mental Trick:** Simply **drop the word `"Million"` and replace it with `× 10`** (stick one `0` on the front number). You already divided by `100,000` in your head!

| Daily Volume Unit | Formula | Mental Trick | Examples |
| :--- | :--- | :--- | :--- |
| **Millions / day** | **`(Millions number) × 10 = Average RPS`** | Drop `"Million"`, stick **one `0`** on the front number | `50M/day -> 50 × 10 = 500 RPS`<br>`20M/day -> 20 × 10 = 200 RPS`<br>`500M/day -> 500 × 10 = 5,000 RPS` |
| **Billions / day** | **`(Billions number) × 10,000 = Average RPS`** | Drop `"Billion"`, stick **four `0`s** on (`1B ÷ 100k = 10,000`) | `1B/day -> 10,000 RPS`<br>`2B/day -> 20,000 RPS` |

### Peak RPS Rule (Zero-Protection Method)
```text
Peak RPS = Average RPS x Peak Multiplier
```
- **Multiply the front digits first**, then **copy the exact same number of zeros over** so no extra zeros slip in.
- Example: `100 x 3` -> front digits `1 x 3 = 3`, copy two zeros -> **`300`** (NOT `3,000`).
- Example: `5,000 x 3` -> front digits `5 x 3 = 15`, copy three zeros -> **`15,000`**.

---

## 4. The "Add the Blocks" Rule & Zero-Math Storage Pairings

Every unit is just a stack of `3-zero` blocks — **just add the two numbers**:
- **0** = `Byte` (`1`) · **1** = `K` / `KB` (`10^3`) · **2** = `M` / `MB` (`10^6`) · **3** = `B` / `GB` (`10^9`) · **4** = `T` / `TB` (`10^12`) · **5** = `PB` (`10^15`)

> **Example:** `Million (2) × KB (1)` = `3` -> **`GB`** · `Billion (3) × KB (1)` = `4` -> **`TB`**

Only plug **WRITE volume** into storage calculations! Pair the count unit with the item size directly — zero long multiplication required:

| Count Unit | × | Item Size | = | Daily Storage | Block Sum |
| :--- | :-: | :--- | :-: | :--- | :--- |
| **`1 Thousand (K)`** | × | **`1 KB`** | = | **`1 MB`** | `1 + 1 = 2` |
| **`1 Thousand (K)`** | × | **`1 MB`** | = | **`1 GB`** | `1 + 2 = 3` |
| **`1 Million (M)`** | × | **`1 Byte`** | = | **`1 MB`** | `2 + 0 = 2` |
| **`1 Million (M)`** | × | **`1 KB`** | = | **`1 GB`** | `2 + 1 = 3` |
| **`1 Million (M)`** | × | **`1 MB`** | = | **`1 TB`** | `2 + 2 = 4` |
| **`1 Billion (B)`** | × | **`1 Byte`** | = | **`1 GB`** | `3 + 0 = 3` |
| **`1 Billion (B)`** | × | **`1 KB`** | = | **`1 TB`** | `3 + 1 = 4` |
| **`1 Billion (B)`** | × | **`1 MB`** | = | **`1 PB`** | `3 + 2 = 5` |

**Quick Examples:**
- `50M posts/day × 2 KB` = `(50 × 2) × (1M × 1 KB)` = `100 × 1 GB` = **`100 GB/day`**
- `10M records/day × 1 KB` = `10 × 1 GB` = **`10 GB/day`**
- `5M images/day × 2 MB` = `(5 × 2) × (1M × 1 MB)` = `10 × 1 TB` = **`10 TB/day`**

---

## 5. Fast `GB/day -> TB/year` & 5-Year Growth Shortcuts

Since `1 year = 400 days`, `5 years = 2,000 days`, and `1 TB = 1,000 GB`:

```text
TB/year      = (Daily GB × 4) ÷ 10   (multiply by 4, drop one 0)
TB in 5 yrs  = Daily GB × 2          (since 2,000 GB = 2 TB)
```

| Daily Storage | 1-Year (`× 4 ÷ 10`) | 5-Year (`× 2`) |
| :--- | :--- | :--- |
| `10 GB/day` | **`4 TB/year`** | **`20 TB` in 5 years** |
| `100 GB/day` | **`40 TB/year`** | **`200 TB` in 5 years** |
| `250 GB/day` | **`100 TB/year`** | **`500 TB` in 5 years** |

---

## 6. Ingress vs. Egress Bandwidth & Cache RAM Sizing

> **Beginner Intuition (Memory Clue — Never Confuse Them Again!):**
> - **IN**gress = **IN**coming (**IN**to your server = **Uploads / Writes** -> `Peak Write RPS × Size`)
> - **E**gress = **E**xit (**E**xiting your server out to users = **Downloads / Reads** -> `Peak Read RPS × Size`)
> - **Why calculate it?** A standard server network card (NIC) tops out around **`1–10 Gbps`** (`~100 MB/s` to `1 GB/s`), and cloud egress bandwidth costs real money. Bandwidth immediately tells you whether network traffic is **trivial** (Chat: `10 MB/s` -> no CDN needed) or **server-melting** (Image Hosting: `60 GB/s` -> **CDN + S3 Pre-signed URLs mandatory!**).

```mermaid
flowchart LR
    U["Users / Clients"]
    SRV["Your Servers<br/>(NIC ceiling: 1-10 Gbps<br/>~100 MB/s - 1 GB/s)"]

    U -->|"INGRESS (Writes IN)<br/>Peak Write RPS x Item Size"| SRV
    SRV -->|"EGRESS (Reads OUT)<br/>Peak Read RPS x Item Size"| U
```

```text
Peak Bandwidth = Peak RPS × Item Size
```

- **Bytes to Bits (for Network NIC sizing):** Multiply `MB/sec` or `GB/sec` by **`8`** (or **`10`** including TCP/TLS/HTTP overhead) to get `Mbps` / `Gbps` (e.g., `60 GB/sec ≈ 480–600 Gbps` -> requires a CDN, far beyond a single `10–100 Gbps` server NIC).
- **80/20 Cache RAM Sizing Rule (`÷ 5`):** Cache the hottest **20%** of daily read data:
  - `Daily Read Data` = `Daily Reads × Item Size`
  - `Cache RAM Needed` = **`Daily Read Data ÷ 5`** *(e.g., `500M reads/day × 1 KB = 500 GB/day` -> `÷ 5` = **`100 GB RAM`**)*
- **Storage Replication Overhead:** Remember to multiply logical storage by **`3x`** when estimating raw physical disk (for 3-way replication + indexes).

### Backup, Replication & Blob (S3) Mental Math Cheat Note
| What You're Sizing | Fast Mental Math Rule | Instant Example |
| :--- | :--- | :--- |
| **Live DB Physical Disk (Replication)** | **`Logical Storage × 3`** *(1 Primary + 2 Replicas across AZs)* | `10 TB` logical -> **`30 TB`** raw DB disk |
| **DB Backups / Snapshots** | **`+ 1x` to `+ 2x` Logical** *(incremental + compressed snapshots stored in S3/Glacier)* | `10 TB` DB -> **`~10–20 TB`** backup storage |
| **Blob / Media Uploads (S3)** | **WRITES ONLY:** `1M × 1 MB = 1 TB/day` · **`TB/day × 400 = TB/yr`** · **`TB/day × 2 = PB in 5 yrs`** | `5M × 2 MB = 10 TB/day` -> **`4 PB/yr`** |
| **Multi-Resolution / Thumbnails** | **`Raw Media × 2` to `× 3`** *(original + thumbnails or `360p/720p/1080p` video renditions)* | `10 TB/day` raw -> **`~20–30 TB/day`** total |
| **S3 Replication Trap** | **Do NOT multiply S3 cost by `3x`!** S3 already replicates across 3+ AZs internally (`99.999999999%` durability) | `100 TB` in S3 = billed for **`100 TB`** (not `300 TB`) |
| **Quick S3 Monthly Cost** | **S3 Standard:** `~$23 / TB / month` · **S3 Glacier Archive:** `~$1–$4 / TB / month` | `100 TB` in S3 Standard ≈ **`$2,300 / month`** |

---

## 7. "When Do I Add Which Box?" — Numbers-to-Diagram Guide

Your 4 BotE numbers (`Write RPS`, `Read RPS`, `Storage`, `Bandwidth`) directly tell you which boxes belong on your architecture diagram:

| Box / Component | Exact Trigger (When You NEED It) | When You Do NOT Need It |
| :--- | :--- | :--- |
| **Single SQL Primary** *(on Block Storage / EBS / NVMe)* | Default starting point for structured data, ACID transactions, and **`≤ 1k–5k peak writes/sec`** | Never put multi-MB images/videos inside SQL rows |
| **DB Replication (Primary + Read Replicas)** | **Always** add 1 Standby replica for **High Availability (failover)**; add Read Replicas when **Read RPS > 1k–5k** (up to `~5k–20k` reads/replica) | Doesn't fix high **Write RPS** (all writes still hit the single primary) |
| **Redis Cache (Single Node)** | **Peak Read RPS is `5k–50k/sec`** (or hot keys hammer the DB) and hot working set fits in **`25–100 GB` RAM** | Overkill if Peak Read RPS is `< 500` and DB latency is already `< 10ms` |
| **Redis Cluster (Sharded Cache)** | **Peak Read RPS > `50k–100k/sec`** OR hot cache RAM needed exceeds **`~100 GB`** | Don't complicate with a cluster if 1 primary + 1 replica Redis handles it |
| **Sharded DB / Wide-Column NoSQL** | **ONLY when Peak Write RPS > `1k–5k/sec`** (e.g., Chat at `10k writes/s`) OR logical storage exceeds **multi-TB** on one machine | **Never shard** if Peak Write RPS is `300` and storage is `4 TB/yr`! |
| **Object Storage (S3 / GCS)** | Storing unstructured binary files (**images, videos, PDFs, backups**) — infinitely scalable & cheap | Not for low-latency random-access database rows |
| **Block Storage (AWS EBS / Local NVMe)** | Underlying raw disk attached to **VMs and Databases** (Postgres, Kafka brokers) needing fast random I/O | Not served directly to end-user browsers (use S3 + CDN instead) |
| **CDN (CloudFront / Cloudflare)** | **Peak Egress Bandwidth is in `GB/sec`**, heavy static media (images/video/JS), or global users needing low latency | Not needed for small dynamic JSON APIs (`< 50 MB/s` egress) or private user-specific writes |
| **Message Queue (Kafka / SQS)** | Slow writes (`> 200ms`), fan-out (1 post -> 10k followers), traffic spikes, or flaky 3rd-party APIs (email/PSP) | Not needed for simple synchronous CRUD that finishes in `< 20ms` |

---

## 8. Single-Node Hardware Ceilings & Latency Numbers

```mermaid
flowchart TD
    IN["Daily Traffic Input<br/>(Writes/day & Reads/day)"]
    WRPS["Write RPS<br/>M/day x 10 x Peak"]
    RRPS["Read RPS<br/>M/day x 10 x Peak"]
    STOR["Storage (WRITES ONLY!)<br/>1M x 1 KB = 1 GB/day<br/>GB/day x 4 / 10 = TB/year"]

    W_DEC{"Peak Write RPS<br/>above 1k-5k?"}
    R_DEC{"Peak Read RPS<br/>Bucket?"}
    W_OK["Single SQL Primary OK<br/>(Do NOT shard yet!)"]
    W_SCALE["Async Queue / NoSQL / Shard"]
    R_OK["Single SQL Primary /<br/>Read Replica OK"]
    R_CACHE["Add Redis Cache<br/>(50k-100k ops/sec per node)"]
    R_CDN["Redis Cluster + CDN<br/>(50k+ RPS or heavy media)"]

    IN --> WRPS --> W_DEC
    IN --> RRPS --> R_DEC
    IN --> STOR

    W_DEC -->|"No"| W_OK
    W_DEC -->|"Yes"| W_SCALE
    R_DEC -->|"Under 5k RPS"| R_OK
    R_DEC -->|"5k - 50k RPS"| R_CACHE
    R_DEC -->|"50k+ RPS / Media"| R_CDN
```

Once you have your Peak RPS, drop it into a bucket to decide what boxes you actually need:

| Component | Single-Node Ceiling | Decision When Exceeded |
| :--- | :--- | :--- |
| **Single SQL DB Primary** *(durable OLTP with indexes)* | **`~1,000 to 5,000 writes/sec`** | Add async write buffering (Queue), switch to write-optimized NoSQL, or Shard |
| **Indexed SQL Read Replica** | **`~5,000 to 20,000 reads/sec`** | Add Redis cache or more read replicas |
| **Single In-Memory Cache (Redis)** | **`~50,000 to 100,000 ops/sec`** (`25–100 GB` RAM) | Add Redis Cluster / horizontal cache sharding + CDN at the edge |
| **Stateless App Server** | **`~500 to 2,000 RPS`** (CPU/IO dependent) | Scale horizontally behind a Load Balancer |

### Essential Latency Numbers Every Engineer Should Know
| Operation | Typical Latency |
| :--- | :--- |
| L1/L2 Cache / RAM access | `~1–100 ns` |
| NVMe SSD random read | `~0.1 ms` |
| Redis / Same-DC network round trip | `~0.5–1 ms` |
| Remote SQL query (indexed, same DC) / HDD seek | `~5–50 ms` |
| Cross-region / Cross-continent RTT (US <-> EU/Asia) | `~50–150 ms` |

> **Remember:** If your Peak Write RPS is `300`, a single SQL primary handles it effortlessly — **do not shard it!** If your Peak Read RPS is `15,000`, a single SQL DB will struggle, while a **single Redis node** (`50k–100k ops/sec`) absorbs it with massive headroom.
