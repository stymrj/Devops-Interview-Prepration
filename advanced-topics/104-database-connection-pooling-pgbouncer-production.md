# Database Connection Pooling & PgBouncer in Production Interview Preparation Guide

*How to Answer Connection Pooling Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. Why connections are the expensive part
2. Pooling modes and sizing
3. PgBouncer in production
4. Failure stories and monitoring

---

## Why connections are the expensive part

### Q1: Why is opening a database connection expensive?

**How to Answer:**

"A new connection is not just a socket. Postgres forks a backend process per connection, does authentication, sets up TLS, and allocates memory for that session. One connection is cheap, but a few thousand idle ones still eat RAM and make the database spend time managing sessions instead of running queries. That's why I treat connections as a scarce resource, not something every request should create fresh."

**Key Point:** "Every connection costs a process, memory and setup time — pooling reuses that cost."

---

### Q2: What problem does connection pooling actually solve?

**How to Answer:**

"Pooling keeps a small set of warm connections and lends them out to many clients. My app can have hundreds of threads or pods, but the database only sees a bounded number of real backends. It also protects the database during traffic spikes, because extra clients queue at the pool instead of overwhelming Postgres. In short, the pool is a shock absorber between a chatty application tier and a database that likes calm."

**Key Point:** "The pool bounds database connections no matter how wide the app tier scales."

---

### Q3: My app already has a pool, like HikariCP or node-postgres. Why add PgBouncer?

**How to Answer:**

"An in-app pool only controls one process. If I run fifty pods with a pool of twenty each, that's a thousand connections hitting Postgres, and each pod thinks it's being reasonable. PgBouncer sits in front of the database and enforces one global limit across every client. I usually keep both: a small app pool for local reuse, and PgBouncer as the global gatekeeper."

**Key Point:** "App pools are per-process; PgBouncer enforces the global limit."

---

## Pooling modes and sizing

### Q4: What are PgBouncer's pooling modes?

**How to Answer:**

"There are three. Session mode gives a client a server connection for its whole session, which is safest but pools the least. Transaction mode returns the connection after each transaction, which is where the real multiplexing happens and what I use by default. Statement mode returns it after every statement, but that breaks multi-statement transactions, so I rarely touch it."

```ini
pool_mode = transaction
default_pool_size = 20
max_client_conn = 1000
```

**Key Point:** "Transaction mode is the default choice; session mode is the safe fallback."

---

### Q5: What breaks when you switch to transaction mode?

**How to Answer:**

"Anything that assumes session state survives between transactions. Prepared statements, session-level `SET` variables, advisory locks and `LISTEN/NOTIFY` can all break or behave strangely. My fix is to audit the app for those features first, use `SET LOCAL` inside transactions, and move the few clients that truly need sessions to a separate session-mode pool. PgBouncer also supports prepared statements in transaction mode in recent versions, but I still test before trusting it."

**Key Point:** "Transaction mode breaks session state — audit for it before switching."

---

### Q6: How do you size a pool?

**How to Answer:**

"I start from the database side, not the app side. A common starting point is around two to four times the CPU core count for active connections, because beyond that queries mostly queue inside Postgres and context switching hurts. Then I watch wait time and active sessions and tune from real load. A bigger pool feels safer, but it usually just moves the queue into the database where it's harder to see."

```sql
select state, count(*) from pg_stat_activity group by state;
```

**Key Point:** "Size from database cores and measured waits, not from app pod count."

---

### Q7: What happens when the pool is exhausted?

**How to Answer:**

"Clients wait in PgBouncer's queue until a server connection frees up or a timeout fires. That's actually the behaviour I want, because queueing at the pool is visible and bounded. But I always set timeouts, so a stuck query can't make every request hang forever. If the queue keeps growing, the real fix is slow queries or a bigger database, not a bigger pool."

```ini
query_wait_timeout = 30
server_idle_timeout = 600
```

**Key Point:** "Queueing at the pool is fine; queueing without timeouts is an outage."

---

## PgBouncer in production

### Q8: Where do you run PgBouncer?

**How to Answer:**

"Close to the app, usually as a sidecar per pod or a small deployment per service, so there's no single shared bottleneck for the whole cluster. A sidecar keeps latency tiny and failure blast radius small, but I have to be careful that total pool sizes across pods still respect the database limit. A central PgBouncer is simpler to reason about, but then it needs to be highly available itself. I pick based on how many services share the database."

**Key Point:** "Sidecar for isolation, central for simplicity — either way, count the total."

---

### Q9: How does authentication work through PgBouncer?

**How to Answer:**

"PgBouncer authenticates clients itself, then connects to Postgres with the credentials it holds. I keep its user list in a file or let it query the database with an auth function, and I rotate those passwords like any other secret. One trap is MD5 versus SCRAM — if Postgres uses SCRAM, PgBouncer needs the right setup or logins fail in confusing ways. I test auth changes in staging first, because breaking the pooler breaks everything."

**Key Point:** "PgBouncer is an auth boundary — treat its credentials as production secrets."

---

### Q10: How do you handle a database failover with PgBouncer in front?

**How to Answer:**

"The pooler should point at a stable endpoint, like a load balancer or a DNS name that moves to the new primary, so apps don't need new connection strings. During failover I expect a brief burst of errors and reconnects, so the app needs retry logic with backoff for idempotent work. I also keep server lifetime and idle timeouts sensible, so stale connections to the old primary get recycled quickly. The goal is a short blip, not a restart of every pod."

**Key Point:** "Stable endpoint plus app retries turns failover into a blip."

---

## Failure stories and monitoring

### Q11: What do you monitor on PgBouncer?

**How to Answer:**

"I watch active and waiting clients, active and idle server connections, and how long clients wait for a connection. Rising wait time with a full server pool tells me the database or the queries are the bottleneck. I use the admin console's `SHOW POOLS` and `SHOW STATS`, and export them to Prometheus. If I only monitor the database, I miss the queue forming in front of it."

```sql
-- connect to the pgbouncer admin database
SHOW POOLS;
SHOW STATS;
```

**Key Point:** "Client wait time is the earliest warning that the database is saturated."

---

### Q12: Tell me about a connection-related incident and how you'd debug it.

**How to Answer:**

"The classic one is 'too many connections' during a traffic spike, often because every pod opened its full app pool at once. First I'd check `pg_stat_activity` to see who holds connections and whether they're active or idle in transaction. Idle-in-transaction sessions usually mean the app opened a transaction and went away, which is an app bug, not a capacity problem. Short term I'd cap clients at the pooler and kill stuck sessions carefully; long term I'd fix pool sizes and add statement timeouts."

```sql
select pid, usename, state, wait_event_type, now() - xact_start as xact_age
from pg_stat_activity where state <> 'idle' order by xact_start;
```

**Key Point:** "Check who holds connections and why before raising any limit."
