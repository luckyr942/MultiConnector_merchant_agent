Backend interview prep · fintech edition

# How a payments backend works, end to end

One map of every part of a backend like FamPay's, one payment traced through it step by step, and the fundamentals behind each box. Click any box on the map to see what it does and what interviewers ask about it.

1 · The system map

## Every box, and how a request moves between them

2 · One request, traced

## What happens when a user pays ₹200

Step through it. The map above lights up the parts involved in each step.

```
-- Step 5 in SQL: move money safely inside one transaction
BEGIN;
SELECT balance_paise FROM wallets WHERE user_id = 42 FOR UPDATE;  -- lock this row
-- app checks: balance_paise >= 20000, else ROLLBACK
INSERT INTO payments (id, user_id, amount_paise, status, idempotency_key)
     VALUES ('pay_81', 42, 20000, 'PENDING', 'a1b2-c3');           -- unique key blocks duplicates
INSERT INTO ledger (payment_id, account, debit_paise, credit_paise)
     VALUES ('pay_81', 'user:42', 20000, 0),
            ('pay_81', 'merchant:7', 0, 20000);                    -- double entry: debits = credits
UPDATE wallets SET balance_paise = balance_paise - 20000 WHERE user_id = 42;
COMMIT;                                                             -- all of it happens, or none of it
```

3 · The fundamentals

## What you need solid before the interview

### HTTP and REST APIs

- **Methods:** GET reads, POST creates, PUT replaces, PATCH updates part, DELETE removes.
- **Idempotent** means calling it twice has the same effect as once. GET, PUT and DELETE are; POST is not. That's why payments need an idempotency key.
- **Status codes:** 200 OK, 201 Created, 400 bad input, 401 not logged in, 403 not allowed, 404 not found, 409 conflict, 429 rate limited, 500 server bug, 503 overloaded.
- **Stateless:** each request carries everything needed (token, params), so any server can handle it.
- **Pagination:** offset (`?page=50`) gets slow on big tables; cursor (`?after=id_123`) stays fast.

They askWhat's the difference between 401 and 403? Why is offset pagination slow at page 10,000? Is PUT idempotent?

### Authentication

- **Sessions:** server stores a session ID (often in Redis); the browser sends a cookie. Easy to revoke.
- **JWT:** a signed token carrying the user ID. Servers verify the signature without a DB lookup. Hard to revoke, so keep access tokens short-lived (15 min) with a refresh token.
- **Passwords:** never store plain text. Hash with bcrypt or argon2, which are slow on purpose and salted.
- **Authentication vs authorization:** who you are vs what you may do.

They askHow would you log a user out everywhere if you use JWTs? Why not hash passwords with SHA-256?

### Databases: indexes and queries

- **Index** = a sorted lookup structure (B-tree) so the DB doesn't scan every row. Speeds reads, slows writes slightly.
- **Composite index** `(user_id, created_at)` helps queries that filter on `user_id` first. Column order matters.
- **EXPLAIN ANALYZE** shows whether a query used an index or did a full scan.
- **N+1 problem:** 1 query for 100 orders, then 100 queries for their users. Fix with a JOIN, or `select_related` / `prefetch_related` in Django.
- **SQL vs NoSQL:** Postgres for money and relations (transactions, constraints). Key-value/document stores for simple, very fast lookups.

They askYour transaction history API is slow. How do you find out why? Which index would you add?

### Transactions and concurrency

- **ACID:** Atomic (all or nothing), Consistent (rules hold), Isolated (concurrent transactions don't see each other's half-done work), Durable (committed survives a crash).
- **Isolation levels:** Read Committed (Postgres default) → Repeatable Read → Serializable. Stronger means fewer anomalies but more conflicts.
- **Race condition:** two requests both read balance ₹200 and both spend ₹200. Fix with `SELECT … FOR UPDATE` (pessimistic lock) or a version column (optimistic lock).
- **Deadlock:** two transactions wait on each other. Avoid by always locking rows in the same order.

They askTwo taps on Pay arrive 5 ms apart. Walk me through how you stop a double debit. Optimistic or pessimistic locking here?

### Caching

- **Cache-aside:** read cache → on miss read DB → write into cache with a TTL. The most common pattern.
- **Invalidation:** on update, delete the cache key so the next read refills it.
- **Stampede:** a hot key expires and 1,000 requests hit the DB at once. Fix with a lock on refill or slightly random TTLs.
- **Don't cache** anything that must be exact right now, like a wallet balance used to approve a payment. Read it from the DB inside the transaction.

They askWhat would you cache in a payments app, and what would you never cache? How do you keep cache and DB consistent?

### Queues and background work

- **Why:** do slow or non-critical work (notifications, rewards, analytics) after replying to the user.
- **At-least-once delivery:** a message can arrive twice, so consumers must be idempotent (check "already processed?").
- **Retries with backoff** (1s, 2s, 4s…) and a **dead-letter queue** for messages that keep failing.
- **RabbitMQ / Celery:** task queues, a message is removed once done. **Kafka:** a durable log many consumers can replay; good for events.

They askThe notification worker crashed mid-batch. What happens to those messages? Kafka or RabbitMQ for payment events, and why?

### Money-specific rules

- **Store paise as integers** (`20000`, not `200.00` as a float). Floats round wrongly.
- **Idempotency key:** the client sends a unique ID per payment; the server stores it with a unique constraint and returns the saved result for repeats.
- **Double-entry ledger:** every movement is a debit and a matching credit. Never just overwrite a balance with no history.
- **Unknown state:** if the bank call times out, mark the payment PENDING and check its status later. Never assume it failed.
- **Reconciliation:** a daily job compares your records with the bank's and flags mismatches.

They askThe bank API timed out. Did the money move? What do you show the user, and what does your system do next?

### Scaling

- **Vertical:** bigger machine. **Horizontal:** more machines behind a load balancer; needs stateless servers.
- **Read replicas:** copies of the DB for reads. They lag slightly, so read your own just-written data from the primary.
- **Sharding:** split data across DBs by a key such as `user_id`. Powerful but makes cross-shard queries hard; do it last.
- **Bottleneck first:** measure (metrics, load test) before changing anything.

They askTraffic grows 10x on a cricket final night. What breaks first, and what do you do about it?

### Reliability

- **Timeouts** on every outside call. No timeout means one slow partner can freeze all your servers.
- **Retries** only for safe (idempotent) operations, with backoff and a limit.
- **Circuit breaker:** after many failures, stop calling a partner for a while and fail fast.
- **Rate limiting:** token bucket (allows short bursts) or sliding window, usually counted in Redis.

They askDesign a rate limiter for 100 requests per minute per user. Where does the counter live?

### Observability

- **Logs:** what happened, with a request ID so you can follow one request.
- **Metrics:** numbers over time: requests/sec, error rate, p95 latency, queue length.
- **Traces:** one request's path across services, showing where time went.
- **Alerts** on symptoms users feel (error rate, latency), not on every CPU spike.

They askUsers say payments feel slow since yesterday. How do you find the cause?

4 · System design answers

## A structure for any design question

| Step | What to say | Time |
| --- | --- | --- |
| Requirements | Ask what it must do, how many users, read-heavy or write-heavy, what must never go wrong. | 3 min |
| APIs | List 3–5 endpoints with request and response shapes. | 3 min |
| Data model | Tables, key columns, indexes, which DB and why. | 5 min |
| High-level design | Draw the boxes from the map above that you actually need. | 5 min |
| Deep dive | Pick the hard part: concurrency, failure, a hot key, a slow partner. | 10 min |
| Scale and trade-offs | What breaks at 10x, and what you'd add: cache, queue, replicas, sharding. | 4 min |

Practice questions: a URL shortener, a rate limiter, a notification system, a wallet with transfers between users, and remote code execution.

5 · Connect it to your own work

## You've already built most of these boxes

Dropp**Transactions and locking**MongoDB ACID transactions and state-machine checks against double-booking are the same problem as stopping a double debit.

Pulse**Queues and scaling**RabbitMQ workers and Redis Pub/Sub across stateless WebSocket servers map onto Celery, Kafka and horizontal scaling.

Aura**Unknown outcomes**The confirmation gate before an AI order is placed is the same idea as never assuming a payment succeeded without confirmation.