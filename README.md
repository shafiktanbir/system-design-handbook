# System Design & BotE Mental Math Handbook

A fast, searchable personal reference for **Principal-level System Design** and **zero-calculator Back-of-the-Envelope (BotE)** estimation.

> **Core Mindset:** System design is managing trade-offs when resources are finite and components inevitably fail. Never add a box without a bottleneck.

---

## 30-Second Interview Cheat Sheet

| Category | Rule / Shortcut | Instant Example |
| :--- | :--- | :--- |
| **Golden Rule** | Never add a box without a bottleneck | DB -> LB/CDN -> Cache -> Queue -> Read Replicas -> Sharding |
| **Interview Structure** | `R-C-A-D-S-F-T`: **R**eally **C**lever **A**rchitects **D**esign **S**ystems **F**or **T**rade-offs | Requirements, Capacity, API/Arch, Data Model, Scaling, Failures, Trade-offs |
| **Unit Blocks (No Zero Counting)** | `K` = 3 zeros · `M` = 6 zeros (`10 Lakh`) · `B` = 9 zeros (`100 Crore`) | Read number + unit block directly; never count zeros one by one |
| **Rounding Constants** | `1 day = 100,000 sec` (`10^5`) · `1 year = 400 days` · `Peak = 3x–5x` (`10x` flash) | Never divide by `86,400`; always use base 10 (`1,000`, not `1,024`) |
| **Average RPS (Reads & Writes)** | `Millions/day x 10 = Avg RPS` · `Billions/day x 10,000 = Avg RPS` | `20M/day -> 200 RPS` · `500M/day -> 5,000 RPS` · `1B/day -> 10,000 RPS` |
| **Peak RPS** | `Avg RPS x Peak Multiplier` (multiply front digits, copy exact zeros) | `100 x 3 = 300` (never `3,000`) |
| **Storage Pairing** | `1M x 1 B = 1 MB` · `1M x 1 KB = 1 GB` · `1M x 1 MB = 1 TB` · `1B x 1 KB = 1 TB` | `50M x 2 KB = 100 GB/day` (WRITES only!) |
| **Yearly Storage** | `GB/day -> TB/year`: multiply by `4`, drop one zero (`x 4 / 10`) | `10 GB/day -> 10 x 4 = 40 -> 4 TB/year` |
| **Peak Bandwidth** | `Peak RPS x Item Size` | `2,000 RPS x 2 KB = 4 MB/sec` |
| **Hardware Buckets** | Single SQL Primary: `~1k–5k writes/sec` · Single Redis: `~50k–100k ops/sec` | Exceeds bucket -> add cache, queue, replicas, or shard |

---

## Chapters

1. **[01. Core System Design Fundamentals](/notes/01-core-fundamentals.md)** — The 4 Pillars, CAP trade-offs, and the 5-stage bottleneck-driven growth progression.
2. **[02. Standard Industry Frameworks & Mnemonics](/notes/02-interview-frameworks.md)** — Side-by-side comparison of `R-C-A-D-S-F-T`, `RESHADED`, `PEDALS`, `RADIO`, and Alex Xu's 4-Step Framework.
3. **[03. Back-of-the-Envelope (BotE) Mental Math System](/notes/03-bote-mental-math.md)** — 3-Zero Blocks (Lakh/Crore to K/M/B), No-Zero RPS shortcuts, Storage Pairing cheat codes, and Hardware Ceilings.
4. **[04. Worked Examples & Personal Mistake Checklist](/notes/04-worked-examples-and-traps.md)** — Common traps to avoid, 2 fully worked examples (Social Posts & URL Shortener), and 3 self-test drills with collapsible answers.
