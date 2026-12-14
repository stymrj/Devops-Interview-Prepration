# Caching Strategies & Redis in Production Interview Preparation Guide

*How to Answer Caching and Redis Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [The Core Idea](#the-core-idea)
2. [Invalidation, Stampedes & Failure](#invalidation-stampedes--failure)
3. [Operating Redis in Production](#operating-redis-in-production)

---

## The Core Idea

### Q1: Why add a cache at all — what problem does it actually solve?

**How to Answer:**

"I'd say a cache trades freshness for speed and load. If the same expensive database query runs thousands of times a minute and the answer barely changes, serving it from memory is faster for users and takes real pressure off the database. The cost is complexity: now I have two copies of the truth, and they can disagree. So I cache read-heavy, slow-to-compute, slightly-stale-is-okay data — product pages, session lookups, config — and I don't cache things where a stale read causes real harm, like a bank balance at checkout. My line: cache what's hot, expensive, and tolerant of being a little old."

**Key Point:** "Cache what's hot, expensive, and tolerant of being a little old."

---

### Q2: Cache-aside, read-through, write-through, write-behind — which do you use?

**How to Answer:**

"Most of the time I use cache-aside, because it's simple and the app stays in control. The app checks the cache first, and on a miss it reads the database, writes the result into the cache with a TTL, and returns it. Read-through is the same idea but the cache library does the loading for me. Write-through updates the cache and database together on every write, so reads are always fresh but writes get slower. Write-behind queues the database write for later, which is fast but risky if the cache dies before flushing. My line: cache-aside by default, write-through when freshness matters more than write speed."

```python
def get_product(pid):
    cached = redis.get(f"product:{pid}")
    if cached:
        return json.loads(cached)
    product = db.query_product(pid)
    redis.setex(f"product:{pid}", 300, json.dumps(product))
    return product
```

**Key Point:** "Cache-aside by default — the app checks, loads on miss, and sets a TTL."

---

### Q3: How do you pick a TTL?

**How to Answer:**

"I start from how stale the data is allowed to be, not from a round number. If a price can be wrong for five minutes without hurting anyone, a five-minute TTL is fine; if it changes once a day, I can go much longer and lean on explicit invalidation. Short TTLs mean more database load and more misses; long TTLs mean staler data and more memory held. I also add jitter — randomising the TTL a bit — so thousands of keys don't all expire in the same second. My line: the TTL is a freshness budget, and I spend only what the business can afford."

```bash
# 300s TTL plus up to 60s of jitter, so keys don't expire in a herd
redis-cli SET product:42 '{...}' EX $((300 + RANDOM % 60))
```

**Key Point:** "TTL is a freshness budget — set it from staleness tolerance, then add jitter."

---

### Q4: Redis or Memcached — how do you choose?

**How to Answer:**

"For most things I reach for Redis because it does more than cache. Memcached is a simple, fast, multi-threaded key-value store and it's great at exactly that one job. Redis adds data structures — hashes, sorted sets, lists — plus persistence, replication, pub/sub, and things like rate limiting and leaderboards in the same box. The trade-off is Redis is mostly single-threaded for commands, so one huge key or a slow command can block everyone. If I only need a dumb fast cache at massive scale, Memcached is honest; if the cache is also doing sessions, locks, or counters, Redis wins. My line: Memcached caches, Redis caches and does five other jobs."

**Key Point:** "Memcached caches; Redis caches and does five other jobs."

---

## Invalidation, Stampedes & Failure

### Q5: Cache invalidation is famously hard — how do you handle it?

**How to Answer:**

"I keep it boring: delete, don't update. When the underlying data changes, I delete the cache key and let the next read repopulate it — updating the cache in place invites race conditions where an older write lands after a newer one. Then I layer a TTL underneath as a safety net, so even if an invalidation is missed, the stale value dies on its own. For data that's written from many places, I version the key instead — like `product:42:v7` — and bump the version on change, so old entries just become unreachable. My line: invalidate by deleting, backstop with a TTL, and version keys when deletes get messy."

**Key Point:** "Delete on write, backstop with TTL, version keys when deletes get messy."

---

### Q6: What is a cache stampede, and how do you prevent one?

**How to Answer:**

"A stampede is when a popular key expires and a thousand requests all miss at once and hit the database together — the cache was protecting the database, and suddenly it isn't. I prevent it a few ways: jittered TTLs so keys don't expire together, a short lock so only one request rebuilds the value while others wait or serve the slightly stale copy, and refreshing hot keys before they expire. The stale-while-revalidate idea is my favourite — serve the old value instantly, rebuild in the background. My line: never let a thousand requests discover the same miss at the same time."

```python
# Only one worker rebuilds; everyone else serves stale briefly
if redis.set(f"lock:{key}", "1", nx=True, ex=10):
    value = rebuild_from_db()
    redis.setex(key, 300, value)
    redis.delete(f"lock:{key}")
```

**Key Point:** "One request rebuilds, the rest serve stale — never a thousand misses at once."

---

### Q7: What happens when the cache goes down entirely?

**How to Answer:**

"That's the question that decides whether my cache is an optimisation or a single point of failure. If every request falls through to the database at full traffic, the database may fall over next — that's a cascading failure. So I design for it: connection timeouts on the cache client so requests don't hang, a circuit breaker or simple fallback so a dead cache means 'skip caching' instead of errors, and enough database headroom — or load shedding — to survive a cold cache. I also warm the cache gradually after a restart instead of letting it fill under full load. My line: the app must survive a cold, empty, or dead cache, because one day it will have to."

**Key Point:** "The app must survive a cold, empty, or dead cache — design the fallback first."

---

### Q8: Cache penetration, breakdown, avalanche — what's the difference?

**How to Answer:**

"I keep them straight by what causes the database hit. Penetration is requests for keys that don't exist anywhere, so every lookup misses the cache and hits the database — I fix that by caching the empty result briefly or checking a bloom filter first. Breakdown is one hot key expiring under heavy load — that's the stampede case, fixed with locks and stale-while-revalidate. Avalanche is many keys expiring together, or the whole cache dying, so the database gets everything at once — jittered TTLs and a survivable fallback fix that. My line: penetration is fake keys, breakdown is one hot key, avalanche is everything at once."

**Key Point:** "Penetration is fake keys, breakdown is one hot key, avalanche is everything at once."

---

## Operating Redis in Production

### Q9: How do you stop Redis from running out of memory?

**How to Answer:**

"I set a memory limit and an eviction policy on purpose, instead of letting the OOM killer decide. For a pure cache I use `allkeys-lru` or `allkeys-lfu`, so Redis evicts the least useful keys when it's full and keeps serving. If some keys must never be evicted — sessions, say — I use `volatile-lru` so only keys with a TTL are candidates, or better, I split cache and non-cache data into separate instances. I watch memory usage, evicted-keys rate, and hit ratio, because a rising eviction rate means the cache is too small for its working set. My line: a cache that can't evict is just a database with worse durability."

```bash
redis-cli CONFIG SET maxmemory 2gb
redis-cli CONFIG SET maxmemory-policy allkeys-lfu
redis-cli INFO stats | grep -E 'keyspace_hits|keyspace_misses|evicted_keys'
```

**Key Point:** "Set maxmemory and an eviction policy on purpose — never let OOM decide."

---

### Q10: RDB vs AOF — how does Redis persistence work, and do you need it?

**How to Answer:**

"It depends on whether losing the data hurts. RDB snapshots the dataset to disk at intervals — compact and fast to restore, but I can lose everything since the last snapshot. AOF logs every write command, so recovery replays the log and loses at most about a second with the usual fsync setting, at the cost of bigger files and slower restarts. For a pure cache I often skip persistence entirely, because the database is the source of truth and a cold cache is survivable by design. If Redis holds sessions or queues I can't lose, I turn on AOF and replication. My line: persistence is for data Redis owns; a cache should be rebuildable."

**Key Point:** "Persistence is for data Redis owns; a pure cache should be rebuildable."

---

### Q11: How do you scale Redis — replication, Sentinel, or Cluster?

**How to Answer:**

"I scale reads and availability first, writes last. A primary with replicas lets me spread reads and fail over if the primary dies, and Sentinel automates that failover and tells clients who the new primary is. Cluster shards the keyspace across nodes when one machine's memory or write throughput isn't enough, but it adds real complexity — multi-key operations only work inside one hash slot, and resharding needs care. In practice I'd take a managed service like ElastiCache before hand-running Cluster. My line: replicas for reads and failover, Cluster only when one node genuinely can't hold the data."

**Key Point:** "Replicas for reads and failover; Cluster only when one node can't hold the data."

---

### Q12: Which metrics tell you the cache is healthy?

**How to Answer:**

"Hit ratio is the headline — hits divided by hits plus misses — and if it's dropping, either the TTLs are wrong, the working set outgrew memory, or traffic patterns changed. Then I watch memory usage against maxmemory, evictions per second, connected clients, and command latency, because Redis is single-threaded and one slow command queues everyone behind it. I also alert on replication lag if replicas serve reads, since a lagging replica serves stale data silently. My line: hit ratio says if it's working, evictions and latency say if it's about to stop."

```bash
redis-cli INFO stats | grep -E 'keyspace_hits|keyspace_misses|evicted_keys'
redis-cli INFO memory | grep -E 'used_memory_human|maxmemory_human'
redis-cli --latency-history -i 5
```

**Key Point:** "Hit ratio says if it's working; evictions and latency say if it's about to stop."

---

### Q13: Walk me through caching a product page that's melting your database.

**How to Answer:**

"I'd start by measuring which query is actually hot, because caching the wrong thing just adds a moving part. Then I'd put cache-aside in front of it: key by product id, five-minute TTL with jitter, delete the key whenever the product is updated, and cache empty results briefly so bogus ids don't penetrate to the database. For the hottest products I'd add stale-while-revalidate so expiry never stampedes, and I'd make sure the database could survive a cold cache at peak, even if it's slower. Finally I'd dashboard the hit ratio and database load before and after, so I can prove it worked. My line: measure the hot query, cache-aside with jitter and delete-on-write, and prove it with the hit ratio."

**Key Point:** "Measure the hot query, cache-aside with jitter and delete-on-write, prove it with hit ratio."
