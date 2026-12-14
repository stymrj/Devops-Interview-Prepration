# Caching Strategies & Redis in Production — Hands-On Lab

Nine drills that turn caching answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need Docker and a scratch environment you can break safely. Nothing here touches production — fake data only.

```bash
docker run -d --name cache-lab -p 6379:6379 redis:7
docker exec -it cache-lab redis-cli PING   # expect PONG
```

---

## Exercise 1: Cache-aside by hand

**Goal:** Feel the check → miss → load → store flow from Q2.

**Steps:**

```bash
docker exec -it cache-lab redis-cli
GET product:42                  # (nil) — a miss
SET product:42 '{"name":"keyboard","price":1999}' EX 300
GET product:42                  # hit
TTL product:42                  # counts down from 300
```

**What you should see:** First read misses, you populate the cache yourself, later reads hit until the TTL runs out.

**Why it matters:** Cache-aside puts the app in control — that sentence lands better once you've typed it.

---

## Exercise 2: Delete-on-write invalidation

**Goal:** Practise the Q5 rule: delete, don't update.

**Steps:** Set `product:42` with an old price. Simulate a price change in your "database" (a text file), then `DEL product:42` instead of writing the new value into Redis. Read again and repopulate from the file.

**What you should see:** The next read misses once, then serves the new price. No window where two writers fight over the cached value.

**Why it matters:** Interviewers probe invalidation first; delete-plus-TTL is the boring correct answer.

---

## Exercise 3: Watch a key expire

**Goal:** See TTL behaviour and jitter from Q3.

**Steps:**

```bash
for i in $(seq 1 20); do
  docker exec cache-lab redis-cli SET "key:$i" v EX $((10 + RANDOM % 10)) >/dev/null
done
docker exec cache-lab redis-cli --scan --pattern 'key:*' | wc -l
sleep 12
docker exec cache-lab redis-cli --scan --pattern 'key:*' | wc -l
```

**What you should see:** Keys disappear spread over time, not all in the same second.

**Why it matters:** Jitter is how you stop an avalanche (Q8) before it starts.

---

## Exercise 4: Simulate a stampede, then lock it

**Goal:** Reproduce Q6 and fix it with a rebuild lock.

**Steps:** Write a small script where 20 threads read `hot:key`; on a miss each sleeps 2 seconds (the "database query") and sets the key. Delete the key and run it — count how many "queries" ran. Then add a `SET lock:hot:key 1 NX EX 10` guard so only one thread rebuilds.

**What you should see:** Without the lock, ~20 database hits; with it, exactly one.

**Why it matters:** One rebuild, everyone else waits or serves stale — that's the whole stampede answer.

---

## Exercise 5: Cache the empty result (penetration)

**Goal:** Stop bogus ids from hitting the database every time (Q8).

**Steps:** Look up `product:999999` repeatedly in your script and count database calls. Then store a short-lived empty marker (`SET product:999999 '' EX 60`) on the first miss and check for it before querying.

**What you should see:** Database calls for the fake id drop to one per minute instead of one per request.

**Why it matters:** Penetration is a favourite trap question; negative caching is the simple fix.

---

## Exercise 6: Eviction under memory pressure

**Goal:** Watch `allkeys-lfu` protect the hot keys (Q9).

**Steps:**

```bash
docker exec cache-lab redis-cli CONFIG SET maxmemory 5mb
docker exec cache-lab redis-cli CONFIG SET maxmemory-policy allkeys-lfu
# Fill with junk keys, but keep reading one hot key
docker exec cache-lab redis-cli SET hot:key important
for i in $(seq 1 5000); do docker exec cache-lab redis-cli SET "junk:$i" "$(head -c 2000 /dev/zero | tr '\0' x)" >/dev/null; docker exec cache-lab redis-cli GET hot:key >/dev/null; done
docker exec cache-lab redis-cli INFO stats | grep evicted_keys
docker exec cache-lab redis-cli GET hot:key
```

**What you should see:** Evictions climb, but `hot:key` survives because it keeps being read.

**Why it matters:** A cache that can't evict is a database with worse durability — now you've seen why.

---

## Exercise 7: Kill Redis and survive it

**Goal:** Prove your fallback from Q7 works.

**Steps:** Point a tiny app or script at Redis with a 100ms timeout and a try/except that falls back to the "database" on any Redis error. `docker stop cache-lab`, run requests, then `docker start cache-lab`.

**What you should see:** Requests get slower but still succeed while Redis is down; no hangs, no error pages.

**Why it matters:** "What if the cache dies?" is where senior answers separate from junior ones.

---

## Exercise 8: RDB snapshot and restart

**Goal:** See what persistence does and doesn't save (Q10).

**Steps:**

```bash
docker exec cache-lab redis-cli SET session:abc user-7
docker exec cache-lab redis-cli BGSAVE
docker exec cache-lab redis-cli SET session:xyz user-9   # after the snapshot
docker restart cache-lab
docker exec cache-lab redis-cli GET session:abc
docker exec cache-lab redis-cli GET session:xyz
```

**What you should see:** The snapshotted key survives the restart; the one written after may not, depending on snapshot timing.

**Why it matters:** That gap is exactly the RDB-vs-AOF trade-off in one demo.

---

## Exercise 9: Read the health metrics

**Goal:** Build the Q12 dashboard habit.

**Steps:**

```bash
docker exec cache-lab redis-cli INFO stats | grep -E 'keyspace_hits|keyspace_misses|evicted_keys'
docker exec cache-lab redis-cli INFO memory | grep -E 'used_memory_human|maxmemory_human'
docker exec cache-lab redis-cli INFO clients | grep connected_clients
```

Compute hit ratio = hits / (hits + misses). Then flush the cache (`FLUSHALL` on this scratch instance only) and watch the ratio collapse and recover.

**What you should see:** A cold cache shows a terrible hit ratio that climbs as it warms.

**Why it matters:** Hit ratio, evictions, latency — those three numbers are your production answer.
