# 09. Top 6 FAANG / MAANG Design Blueprints

Memorize these **6 canonical patterns**. Almost every FAANG/MAANG system design prompt is a variation or combination of these six architectures.

---

## 1. URL Shortener (TinyURL / Bit.ly) — *Read-Heavy + Key Generation*
- **Core Bottleneck:** `50:1` read-to-write ratio in our [Chapter 04 Example B](/notes/04-worked-examples-and-traps.md) (`15k peak read RPS` vs. `300 peak write RPS`).
- **Key Generation (7-char vs. 11-char Math!):**
  - **7 Base62 chars** (`[0-9a-zA-Z]`) hold `62^7 ≈ 3.5 Trillion` (`~42 bits`) -> use a **Key Generation Service (KGS) / range-allocated counter** (scrambled via a bijective Feistel permutation so URLs aren't guessable/enumerable).
  - *(Trap check: a full 64-bit [Snowflake ID](/notes/08-distributed-systems-and-reliability.md) encodes to **11 Base62 chars**, NOT 7!)*
- **Redirect Status Code:** **`302 Found`** (temporary) if you need click analytics or want to edit/revoke destination URLs later; **`301 Moved Permanently`** if you want browsers to cache the redirect indefinitely (saves server load, but breaks analytics and URL revocation).
- **Architecture:** `Client -> LB -> API -> Redis Cache (hot keys) -> Single SQL Primary` (with async Kafka stream for click analytics).

---

## 2. Distributed Rate Limiter — *Atomic Edge Protection*
- **Core Bottleneck:** Must decide `allow / deny` in `< 2ms` across dozens of stateless API Gateway nodes without race conditions.
- **Placement:** Inside the **API Gateway / Edge Middleware** (never inside each downstream microservice).
- **Algorithm:** **Token Bucket** or **Sliding Window Counter** stored in **Redis** (see [Chapter 05](/notes/05-networking-apis-and-edge.md)).
- **Concurrency Fix:** Run the read-check-decrement inside a single **Redis Lua script** so it executes atomically (zero race conditions; in Redis Cluster, use `{user_id}` hash tags so keys map to the same slot).
- **Failure Mode:** Decide explicitly — **Fail Open** (allow traffic if Redis is down so checkout stays up) vs. **Fail Closed** (block traffic on sensitive auth/admin endpoints).

---

## 3. News Feed / Social Timeline (X / Instagram) — *Hybrid Fan-Out*

```mermaid
flowchart TD
    POST["Write Path: User Creates Post"]
    SVC["Post Service -> DB"]
    CHECK{"Author Followers<br/>above 10,000 (Celebrity)?"}
    PUSH["Fan-Out on Write (Push)<br/>Kafka -> Workers inject post_id<br/>into followers' Redis feed lists"]
    CELEB["Celebrity Post Cache<br/>(Stored once per celebrity;<br/>no 50M write fan-out!)"]
    READ["Read Path: Feed API<br/>Merge pre-computed Redis feed<br/>+ followed celebrities' latest posts"]

    POST --> SVC --> CHECK
    CHECK -->|"No (Normal User)"| PUSH
    CHECK -->|"Yes (Celebrity)"| CELEB
    PUSH -.->|"Read at fetch time"| READ
    CELEB -.->|"Pull & merge at fetch time"| READ
```

- **Why Hybrid Wins Every Interview:**
  - Pure **Push (Fan-out-on-Write):** Instant reads (`O(1)` Redis lookup), but a celebrity with 50M followers creates 50M write tasks per tweet (hotkey meltdown!).
  - Pure **Pull (Fan-out-on-Read):** Zero write amplification, but slow reads (must join 500 followed users on every refresh).
  - **Hybrid:** Push for normal users; Pull + merge at read time for celebrities.

---

## 4. Real-Time Chat (WhatsApp / Slack) — *Stateful WebSockets + Write-Heavy*
- **Core Bottleneck:** Millions of persistent bidirectional connections + high write RPS (`10k+ writes/sec`) + strict message ordering per conversation.
- **Connection Layer:** **WebSocket Gateway** servers (plan `~50k–200k` open sockets per node depending on RAM/file-descriptor tuning). Store `user_id -> gateway_server_id` in **Redis** (Session Service).
- **Message Delivery:** User A sends msg -> Gateway A -> Chat Service -> persists to **Sharded NoSQL (Cassandra/ScyllaDB)** partitioned by `channel_id` (ordered by Snowflake `message_id`) -> looks up User B's gateway in Redis -> pushes over internal pub/sub or falls back to **APNs/FCM Push Notification** if offline. *(For large group chats >500 members, fan out via Kafka workers rather than synchronous gateway loops.)*
- **Presence (Online/Last Seen):** Avoid naive `30s` heartbeats for `100M` concurrent users (`3.3M writes/s`!) — use longer heartbeat intervals, batched updates, and **lazy/on-demand** presence fetches when a chat window opens.

---

## 5. Payment System / Digital Wallet (Stripe / PayPal) — *ACID + Zero Double-Charge*

```mermaid
flowchart TD
    C["Client Request<br/>(Header: Idempotency-Key: uuid)"]
    API["Payment Service"]
    DB["PostgreSQL (Single ACID Transaction)<br/>1. Unique check on idempotency_key<br/>2. Double-Entry Ledger (DR / CR sum = 0)<br/>3. Write Outbox event"]
    KAFKA["Outbox Relay -> Kafka -> Payment Worker"]
    PSP["External PSP (Stripe / Visa / Bank)<br/>(Timeout = UNKNOWN state -> reconcile first!)"]
    RECON["Nightly Reconciliation<br/>(Compare Internal Ledger vs. PSP Settlement)"]

    C --> API --> DB --> KAFKA --> PSP
    PSP -.->|"Signed Webhook (Verify HMAC)"| API
    DB -.-> RECON
    PSP -.-> RECON
```

- **Non-Negotiable Rules:**
  1. **Idempotency Keys** enforced via a unique DB constraint **inside the same ACID transaction** — retries never double-charge.
  2. **Double-Entry Ledger (Immutable Append-Only):** Record positive `DR` (Debit) and `CR` (Credit) rows summing to `0` in **integer cents** (never `float`!), maintain a balance snapshot table (avoid scanning full history), and **lock accounts in sorted `account_id` order** to prevent deadlocks.
  3. **Transactional Outbox + Unknown PSP State:** Write the outbox row inside the same DB transaction. If the external PSP times out, treat the status as **`UNKNOWN`** (query PSP status / wait for **HMAC-verified webhook** before retrying!).
  4. **Reconciliation Job:** Daily batch job comparing internal ledger against external bank/PSP settlement files to catch silent mismatches.

---

## 6. Ticket Booking / Flash Sale (Ticketmaster / Eventbrite) — *High Contention*
- **Core Bottleneck:** 100,000 users clicking the exact same seat (`Seat A12`) in the same second -> must guarantee **zero double-booking**.
- **Two-Phase Seat Hold:**
  1. User selects seat -> **Temporary Hold (5–10 min TTL)** inside a **millisecond** SQL transaction (NEVER hold a DB lock open during a 10-minute checkout!). Use **Optimistic Locking** with lazy expiry:
     `UPDATE seats SET status='HELD', held_by=:uid, held_until=NOW()+INTERVAL '10 min', version=version+1 WHERE id=:seat_id AND version=:expected_version AND (status='AVAILABLE' OR (status='HELD' AND held_until < NOW()))`
     *(If using a Redis lock in front, pair it with **fencing tokens** or keep the DB conditional `UPDATE` as the final source of truth — see [Chapter 08](/notes/08-distributed-systems-and-reliability.md).)*
  2. User completes payment -> confirm seat (`status='BOOKED'`) ONLY if `held_by=:uid AND held_until > NOW()`. If payment settles *after* the hold expired and another user grabbed the seat, trigger an automated **compensating refund**!
- **Flash-Sale Spike Protection:** Put a **Virtual Waiting Room / Queue** in front of the booking service so only `N` users enter the checkout funnel per second while the rest wait cleanly with a queue position.
