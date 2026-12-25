# 05. Networking, APIs & Edge Layer

> **Beginner Intuition:** Before a request ever touches your database, it travels through the **Edge Layer** — DNS finds your server's IP, a CDN serves static files near the user, a Load Balancer spreads traffic across servers, and an API Gateway enforces auth and rate limits.

---

## End-to-End Request Lifecycle

```mermaid
flowchart LR
    C["Client<br/>(Web / Mobile)"]
    DNS["DNS<br/>(Domain -> IP)"]
    CDN["CDN Edge<br/>(Images, JS, Video)"]
    LB["Load Balancer<br/>(L4 / L7 Routing)"]
    GW["API Gateway<br/>(Auth, Rate Limit, SSL)"]
    API["Stateless API<br/>Servers"]

    C -->|"1. Resolve IP"| DNS
    C -->|"2. Static Assets"| CDN
    C -->|"3. API Traffic"| LB --> GW --> API
```

---

## 1. DNS & CDN

| Component | What It Does | When You MUST Mention It |
| :--- | :--- | :--- |
| **DNS (Domain Name System)** | Translates `api.example.com` -> IP address; supports GeoDNS routing to the nearest region | Multi-region systems, global failover, low-latency routing |
| **CDN (Content Delivery Network)** | Caches static assets (images, video chunks, JS/CSS) at edge PoPs close to users | Any media-heavy site (Instagram, YouTube, Netflix, e-commerce) or when peak egress bandwidth is in **GB/sec** |

- **Push CDN:** You upload assets proactively (good for small, rarely changing files).
- **Pull CDN:** Edge fetches from origin (S3/server) on first cache miss and caches with TTL (default for most web apps).

---

## 2. Load Balancers (L4 vs. L7)

A **Load Balancer (LB)** distributes traffic across healthy stateless servers and removes single points of failure (SPOFs).

| Dimension | Layer 4 (Transport — TCP/UDP) | Layer 7 (Application — HTTP/gRPC) |
| :--- | :--- | :--- |
| **Inspects** | TCP/UDP headers (IP + Port; can also pass or terminate TLS) | URL path (`/api/pay`), Headers, Cookies, JWT |
| **Speed** | Ultra-fast, millions of connections/sec | Slightly higher CPU overhead (TLS termination + parsing) |
| **Use Cases** | Raw TCP/WebSocket passthrough, extreme throughput | Path-based microservice routing, sticky sessions, A/B routing |
| **Real-World Tools** | **AWS NLB**, **HAProxy (TCP mode)**, **Linux IPVS / LVS** | **AWS ALB**, **Nginx**, **Envoy**, **Cloudflare**, **Traefik** |

### Real-World Infra: Who Uses L4 vs. L7 & Why?

| Real-World System | Uses L4 or L7? | Why They Choose It |
| :--- | :---: | :--- |
| **WhatsApp / Discord / Slack** *(Chat & Voice)* | **L4** | Maintains millions of persistent **WebSocket / TCP / UDP** connections with ultra-low latency — no need to inspect HTTP headers on every packet. |
| **Multiplayer Games & Zoom** *(Fortnite, WebRTC)* | **L4 (UDP)** | Real-time game/video streams use raw **UDP** (no HTTP at all!), where every millisecond counts. |
| **Databases & Brokers** *(Postgres, Redis, Kafka)* | **L4 (TCP)** | Binary non-HTTP protocols (`5432`, `6379`, `9092`) only need fast, reliable TCP forwarding. |
| **Netflix / Amazon / Uber APIs** *(Microservices)* | **L7** | Needs smart routing by URL (`/orders` vs. `/payments`), **JWT auth checks**, **Canary `5%` rollouts**, and per-route rate limiting. |

> **FAANG Production Pattern (Using Both Together):** Large companies often stack them: **`Users -> L4 LB (NLB / Maglev)`** to absorb millions of raw TCP connections at wire speed -> **`L7 LB / API Gateway (Envoy / ALB)`** for smart HTTP/gRPC microservice routing!

**Common Routing Algorithms:**
- **Round Robin / Weighted Round Robin:** Simple default for uniform stateless servers.
- **Least Connections:** Best when request durations vary widely (e.g., long-lived WebSockets or heavy queries).
- **Consistent Hashing / IP Hash:** Routes the same user/key to the same node (note: IP Hash can skew behind corporate NAT / mobile carriers — prefer user/session key hashing).

> **Interview Habit:** Always deploy Load Balancers in an **Active-Passive** or **Active-Active** pair — a single LB is itself a single point of failure!

---

## 3. Reverse Proxy vs. API Gateway

- **Reverse Proxy (Nginx / Envoy):** Sits in front of servers for TLS termination, compression, load balancing, and hiding internal IPs.
- **API Gateway (Kong / AWS API Gateway / Envoy):** A specialized reverse proxy for microservices that centralizes **authentication (JWT/OAuth)**, **rate limiting**, **request routing**, **logging**, and **protocol translation**.

---

## 4. API Protocols (REST vs. GraphQL vs. gRPC)

| Protocol | Transport / Format | Best For | Trade-off |
| :--- | :--- | :--- | :--- |
| **REST** | HTTP/1.1 or HTTP/2 + JSON | Public APIs, CRUD services, browser/mobile clients | Simple & cacheable, but can over-fetch or under-fetch data |
| **GraphQL** | HTTP + JSON (single endpoint) | Complex UIs (mobile/web) aggregating many entities in 1 round trip | Solves over-fetching, but harder HTTP caching & N+1 query risk |
| **gRPC** | HTTP/2 + Protobuf (binary) | **Internal microservice-to-microservice** high-throughput calls & streaming | Ultra-fast & strongly typed, but not human-readable / limited browser support |

---

## 5. Real-Time Communication Patterns

| Pattern | Direction | How It Works | Best For |
| :--- | :--- | :--- | :--- |
| **Short Polling** | Client -> Server | Client asks every `N` seconds (`GET /updates`) | Simple low-scale status checks (wasteful at scale) |
| **Long Polling** | Client -> Server | Server holds request open until new data arrives or timeout | Legacy fallback when WebSockets aren't available |
| **Server-Sent Events (SSE)** | Server -> Client (1-way) | Persistent HTTP stream pushing updates to client *(use HTTP/2 to avoid HTTP/1.1's 6-connection/domain browser limit)* | Stock tickers, live scores, AI token streaming, notifications |
| **WebSockets** | Full Duplex (2-way) | Persistent TCP connection after HTTP upgrade | Real-time chat (WhatsApp/Slack), multiplayer games, collaborative docs |

---

## 6. Rate Limiting Algorithms

Protect your backend from spikes, DDoS, and noisy neighbors by enforcing limits at the **API Gateway / Edge** backed by **Redis** (using atomic Lua scripts).

| Algorithm | How It Works | Pros | Cons |
| :--- | :--- | :--- | :--- |
| **Token Bucket** *(Default)* | Bucket holds `N` tokens, refilled at fixed rate `R`. Each request spends 1 token. | Allows controlled short bursts; memory-efficient (2 numbers per user) | Needs tuning of bucket size vs. refill rate |
| **Leaky Bucket** | Requests enter a FIFO queue and drain at a constant fixed rate. | Smooth, predictable downstream traffic rate | Bursts get queued/dropped even if downstream is idle |
| **Fixed Window Counter** | Count requests per fixed minute (e.g., `12:00–12:01`). | Trivial to implement (`INCR` + `EXPIRE`) | **Boundary spike bug:** 2x traffic allowed at `12:00:59` + `12:01:01` |
| **Sliding Window Counter** | Weighted average of current + previous window counts. | Smooths boundary spikes with minimal memory *(contrast with exact Sliding Window Log ZSET, which uses more RAM)* | Approximate under sharp bursts across window boundaries |

> **Principal Signal:** Return **`HTTP 429 Too Many Requests`** with `Retry-After` and `X-RateLimit-Remaining` headers. In **Redis Cluster**, wrap keys in hash tags (`rate:{user_id}`) so multi-key Lua scripts hit the same hash slot.

---

## 7. Auth & Security Cheat Sheet (Edge & Service-to-Service)

| Topic | Interview-Ready Rule |
| :--- | :--- |
| **Stateful Sessions vs. Stateless JWT** | **Redis Sessions:** Instant revocation (logout/ban) at the cost of 1 fast Redis lookup. **JWT:** Zero DB lookup per request, but cannot be revoked before expiry -> keep access tokens short-lived (`5–15 min`) + rotating refresh tokens. |
| **OAuth 2.0 / OIDC** | Use **OAuth 2.0** for delegated authorization (scoped access tokens) and **OIDC** for authentication (ID tokens / SSO). |
| **TLS vs. mTLS** | Terminate **TLS** at the Edge/LB for external clients; use **mTLS** (mutual TLS, e.g., Istio/Envoy) for zero-trust internal microservice-to-microservice calls. |
| **Defense in Depth** | **WAF + DDoS** protection at CDN/Edge, **RBAC/ABAC** authorization checks on every endpoint, encryption at rest (KMS), and never store raw secrets or PAN card numbers (use PSP tokenization). |

---

## 8. Real-World Industry Combos ("Use X Together With Y")

Juniors often know individual tools, but interviewers test **which tools belong together in production** and **what trade-off you accept**:

| Real-World Stack | Companies Using It | Why These Tools Pair Together | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Route 53 (DNS) + CloudFront/Cloudflare (CDN) + S3** | **Netflix, Instagram, Airbnb** | CDN absorbs `95–99%` of image/video egress and shields S3 origin from DDoS at global edge PoPs. | Cache invalidation lag when overwriting files (fix: use versioned filenames like `img_v2.jpg`). |
| **L4 LB (AWS NLB) + L7 API Gateway (Envoy / Kong) + Redis Rate Limiter** | **Uber, Stripe, Lyft** | L4 absorbs raw TCP spikes at wire speed; L7 handles JWT auth, path routing, and atomic Redis Lua rate limits (`HTTP 429`). | Extra network hop (`+1–2ms`) and Redis becomes a critical edge dependency (must decide Fail-Open vs. Fail-Closed). |
| **REST/GraphQL (External) + gRPC (Internal Microservices)** | **Netflix, Google, DoorDash** | Browsers/mobile love human-readable JSON (REST/GraphQL); internal high-RPS service calls use binary **gRPC + Protobuf** for 5x lower CPU/bandwidth. | Maintaining `.proto` schemas + API Gateway translation layer. |
| **SSE (1-Way) vs. WebSockets (2-Way) + Redis Pub/Sub** | **ChatGPT (SSE), WhatsApp/Slack (WS)** | Use **SSE** for AI token streaming/live scores (simpler HTTP); use **WebSockets + Redis Pub/Sub** for 2-way chat across multiple gateway servers. | WebSockets are stateful (harder to auto-scale/drain during deploys than stateless HTTP). |
