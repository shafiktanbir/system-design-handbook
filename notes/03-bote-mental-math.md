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

## 6. Bandwidth, Bits vs. Bytes & Cache RAM Sizing

```text
Peak Bandwidth = Peak RPS × Item Size
```

- **Ingress Bandwidth** uses **Peak Write RPS × Write Payload Size**.
- **Egress Bandwidth** uses **Peak Read RPS × Read Payload Size**.
- **Bytes to Bits (for Network NIC sizing):** Multiply `MB/sec` or `GB/sec` by **`8`** (or **`10`** including TCP/TLS/HTTP overhead) to get `Mbps` / `Gbps` (e.g., `60 GB/sec ≈ 480–600 Gbps` -> requires a CDN, far beyond a single `10–100 Gbps` server NIC).
- **80/20 Cache RAM Sizing Rule (`÷ 5`):** Cache the hottest **20%** of daily read data:
  - `Daily Read Data` = `Daily Reads × Item Size`
  - `Cache RAM Needed` = **`Daily Read Data ÷ 5`** *(e.g., `500M reads/day × 1 KB = 500 GB/day` -> `÷ 5` = **`100 GB RAM`**)*
- **Storage Replication Overhead:** Remember to multiply logical storage by **`3x`** when estimating raw physical disk (for 3-way replication + indexes).

---

## 7. Single-Node Hardware Ceilings & Latency Numbers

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
