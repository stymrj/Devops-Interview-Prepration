# Caching Strategies & Redis in Production — Cheat Sheet

## When to cache

| Cache it | Don't cache it |
|---|---|
| Read-heavy, expensive to compute | Stale read causes real harm (checkout balance) |
| Slightly stale is okay | Written far more than read |
| Same answer for many users | Unique per request, never repeats |

## Patterns

| Pattern | How it works | Use when |
|---|---|---|
| Cache-aside | App checks cache, loads DB on miss, sets TTL | Default choice |
| Read-through | Cache library loads on miss | Library supports it cleanly |
| Write-through | Write cache + DB together | Freshness > write speed |
| Write-behind | Queue DB write for later | Rarely — risky if cache dies |

## TTL rules

- TTL = freshness budget: set from staleness tolerance, not round numbers.
- Always add jitter so keys don't expire in a herd.
- TTL is also the invalidation backstop — missed deletes die on their own.

## Invalidation

- Delete on write, don't update in place (avoids write races).
- Next read repopulates (cache-aside).
- Versioned keys (`product:42:v7`) when deletes get messy.

## Failure modes

| Problem | Cause | Fix |
|---|---|---|
| Penetration | Requests for keys that don't exist | Cache empty result briefly, bloom filter |
| Breakdown / stampede | One hot key expires under load | Rebuild lock, stale-while-revalidate |
| Avalanche | Many keys expire together / cache dies | Jittered TTLs, survivable fallback |
| Cache down | Every request falls through to DB | Client timeouts, skip-cache fallback, DB headroom |

## Redis vs Memcached

| | Redis | Memcached |
|---|---|---|
| Data structures | Hashes, sets, sorted sets, lists | Plain key-value |
| Persistence / replication | Yes | No |
| Threading | Mostly single-threaded commands | Multi-threaded |
| Pick when | Sessions, locks, counters, queues too | Pure dumb fast cache at scale |

## Memory & eviction

```bash
CONFIG SET maxmemory 2gb
CONFIG SET maxmemory-policy allkeys-lfu   # pure cache
# volatile-lru = only TTL keys evictable (sessions mixed in — better: split instances)
```

- Rising evictions = working set outgrew memory.
- A cache that can't evict is a database with worse durability.

## Persistence

| | RDB | AOF |
|---|---|---|
| Mechanism | Periodic snapshot | Log every write |
| Data loss | Since last snapshot | ~1s (default fsync) |
| Restore | Fast, compact | Slower, bigger files |
| Pure cache | Often skip both — DB is source of truth | |

## Scaling

- Replicas: spread reads + failover (Sentinel automates promotion).
- Cluster: shard when one node's memory/writes aren't enough; multi-key ops need one hash slot.
- Managed (ElastiCache etc.) before hand-running Cluster.

## Health metrics

```bash
INFO stats   # keyspace_hits / misses -> hit ratio, evicted_keys
INFO memory  # used vs maxmemory
--latency-history
```

- Hit ratio = is it working. Evictions + latency = is it about to stop.
- Watch replication lag if replicas serve reads (silent staleness).
