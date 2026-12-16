# API Gateway & Rate Limiting in Production — Hands-On Lab

Nine drills that turn gateway answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need Docker and a scratch environment you can break safely. Nothing here touches production — fake traffic only.

```bash
docker run -d --name gw-lab-redis -p 6379:6379 redis:7
docker exec gw-lab-redis redis-cli PING   # expect PONG
```

---

## Exercise 1: Fixed-window counter in Redis

**Goal:** Feel the simplest limiter from Q6, including its boundary flaw.

**Steps:**

```bash
docker exec gw-lab-redis redis-cli INCR "rl:client-a:$(date +%Y%m%d%H%M)"
docker exec gw-lab-redis redis-cli EXPIRE "rl:client-a:$(date +%Y%m%d%H%M)" 60
docker exec gw-lab-redis redis-cli TTL "rl:client-a:$(date +%Y%m%d%H%M)"
```

**What you should see:** The counter climbs with each call and the key dies after 60 seconds. Note the key includes the minute — that is exactly where the boundary burst comes from.

**Why it matters:** You can explain the fixed-window burst with a key you typed yourself.

---

## Exercise 2: Prove the boundary burst

**Goal:** Show 2x traffic slipping through across a window edge.

**Steps:** Set a limit of 5 per minute in your head. Run the `INCR` from Exercise 1 five times just before the minute rolls over, then five more just after. Count how many requests passed inside ~10 seconds.

**What you should see:** Ten requests accepted in seconds against a "5 per minute" limit, because the two windows are independent.

**Why it matters:** This is the concrete reason sliding window and token bucket exist.

---

## Exercise 3: Token bucket by hand

**Goal:** Practise the Q6 default: steady refill, burst allowance.

**Steps:**

```bash
# Bucket capacity 5, start full. Spend tokens one at a time.
docker exec gw-lab-redis redis-cli SET bucket:client-a 5
for i in 1 2 3 4 5 6; do docker exec gw-lab-redis redis-cli DECR bucket:client-a; done
# Now refill 2 tokens, as a background refiller would every few seconds.
docker exec gw-lab-redis redis-cli INCRBY bucket:client-a 2
```

**What you should see:** The sixth spend goes negative — that request is the 429. After refill, requests pass again without waiting for a window reset.

**Why it matters:** "Allows bursts, caps the average" stops being a slogan.

---

## Exercise 4: Why the check must be atomic

**Goal:** See the race from Q7.

**Steps:** In two terminals, both run `GET bucket:client-a` when it holds 1, then both `DECR`. Repeat with a Lua script that checks and decrements in one step:

```bash
docker exec gw-lab-redis redis-cli --eval /dev/stdin bucket:client-a <<'LUA'
local t = tonumber(redis.call('GET', KEYS[1]) or '0')
if t < 1 then return 0 end
redis.call('DECR', KEYS[1])
return 1
LUA
```

**What you should see:** The two-step version lets both callers through on one token; the script lets exactly one through.

**Why it matters:** Atomicity is the detail interviewers probe after "use Redis".

---

## Exercise 5: Per-key vs per-IP limits

**Goal:** Feel why Q8 layers limit keys.

**Steps:** Create counters for two API keys behind one shared IP and exhaust one key's limit. Check the other key and the IP counter separately.

```bash
docker exec gw-lab-redis redis-cli SET rl:key:free-user 100
docker exec gw-lab-redis redis-cli SET rl:key:paid-user 3
docker exec gw-lab-redis redis-cli SET rl:ip:203.0.113.7 40
docker exec gw-lab-redis redis-cli MGET rl:key:free-user rl:key:paid-user rl:ip:203.0.113.7
```

**What you should see:** One client can be throttled without touching the other, even from the same IP.

**Why it matters:** NAT-shared IPs are why IP-only limiting punishes innocent users.

---

## Exercise 6: Weighted endpoints

**Goal:** Charge expensive endpoints more, per Q8.

**Steps:** Give a client 10 tokens. A list call costs 1, a report export costs 5. Spend accordingly and watch how fast exports drain the bucket.

```bash
docker exec gw-lab-redis redis-cli SET bucket:client-b 10
docker exec gw-lab-redis redis-cli DECRBY bucket:client-b 5   # one export
docker exec gw-lab-redis redis-cli DECRBY bucket:client-b 1   # one list call
docker exec gw-lab-redis redis-cli GET bucket:client-b
```

**What you should see:** Two exports exhaust what ten list calls would have used.

**Why it matters:** Cost-based limiting is how you protect the expensive path specifically.

---

## Exercise 7: Write the 429 response

**Goal:** Produce the exact headers from Q9.

**Steps:** On paper or in a text file, draft the response for a client limited to 100/minute who has used all 100, resetting in 42 seconds. Include status, `RateLimit-Limit`, `RateLimit-Remaining`, `RateLimit-Reset`, `Retry-After`, and a small JSON error body.

**What you should see:** A response a well-behaved client can act on without guessing.

**Why it matters:** Interviewers check whether your limiter is usable, not just present.

---

## Exercise 8: Fail open vs fail closed table

**Goal:** Make the Q10 decision before an incident forces it.

**Steps:** List five endpoints you know — product list, search, login, password reset, checkout — and mark each fail-open or fail-closed if Redis dies, with one line of reasoning each.

**What you should see:** Reads fail open, credential endpoints fail closed, checkout gets a deliberate, argued answer either way.

**Why it matters:** "It depends, and here's my table" beats a blanket answer every time.

---

## Exercise 9: Retry storm maths

**Goal:** Quantify Q11.

**Steps:** A client sends 100 requests/second. The backend slows down and every request fails once, then succeeds on retry. Compute the load with: (a) no retries, (b) one instant retry, (c) three instant retries, (d) retries with backoff and jitter spread over 10 seconds.

**What you should see:** Instant retries multiply load 2–4x at the worst moment; jitter spreads the same retries so the backend can recover.

**Why it matters:** Numbers make the retry answer land as engineering, not opinion.

---

## Cleanup

```bash
docker rm -f gw-lab-redis
```
