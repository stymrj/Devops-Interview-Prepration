# API Gateway & Rate Limiting in Production Interview Preparation Guide

*How to Answer API Gateway and Rate Limiting Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [What the Gateway Actually Does](#what-the-gateway-actually-does)
2. [Rate Limiting That Holds Up](#rate-limiting-that-holds-up)
3. [Failure, Security & Operations](#failure-security--operations)

---

## What the Gateway Actually Does

### Q1: What is an API gateway, and why not let clients call services directly?

**How to Answer:**

"I think of the gateway as the single front door for all my APIs. Clients call one address, and the gateway routes each request to the right service behind it. That gives me one place for the cross-cutting stuff — auth checks, rate limiting, request logging, and TLS termination — instead of copying it into every service. It also hides my internal layout, so I can split or move services without breaking clients. The trade-off is it's one more hop and one more thing that can go down, so it has to be boring and highly available. My line: one front door, so every service doesn't build its own."

**Key Point:** "One front door for routing, auth, and limits — so services don't each rebuild it."

---

### Q2: API gateway vs load balancer vs ingress — what's the difference?

**How to Answer:**

"They overlap, but they work at different levels. A load balancer mainly spreads traffic across healthy instances of the same thing, often without looking inside the request. An ingress is Kubernetes' way of routing outside HTTP traffic to services in the cluster. An API gateway is API-aware: it understands routes, API keys, quotas, and versions, and it can transform requests or aggregate responses. In practice I might have all three — a load balancer in front, a gateway for API policy, and ingress inside the cluster. My line: load balancer spreads, ingress routes into the cluster, gateway enforces API policy."

**Key Point:** "Load balancer spreads traffic, ingress routes into the cluster, gateway enforces API policy."

---

### Q3: What belongs in the gateway, and what should stay in the service?

**How to Answer:**

"I keep the gateway thin and generic. Routing, TLS, authentication of the caller, rate limiting, request size limits, and access logging all belong there because they're the same for every API. Business rules — whether this user can refund that order — belong in the service, because only the service understands the data. The trap is slowly stuffing business logic into gateway plugins until nobody can change anything safely. If a rule needs database state or domain knowledge, I push it back into the service. My line: gateway checks who you are and how fast you're going; the service decides what you're allowed to do."

**Key Point:** "Gateway: identity and traffic policy. Service: business decisions."

---

### Q4: How do you handle auth at the gateway without trusting it blindly?

**How to Answer:**

"The gateway validates the token — signature, expiry, issuer — so obviously bad requests die early and cheap. Then it passes the verified identity to the service, usually as headers or a short-lived internal token. The catch is the service must only accept that identity from the gateway, otherwise anyone who can reach the service directly can forge the header. So I lock the service down with network policy or mTLS so only the gateway can call it. And authorisation for the actual resource still happens in the service. My line: gateway proves who you are, network rules prove the call came through the gateway, service decides access."

```yaml
# Only the gateway may reach the service — identity headers are trusted from nowhere else
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: orders-only-from-gateway }
spec:
  podSelector: { matchLabels: { app: orders } }
  policyTypes: [Ingress]
  ingress:
    - from: [{ podSelector: { matchLabels: { app: api-gateway } } }]
      ports: [{ port: 8080 }]
```

**Key Point:** "Validate at the gateway, but only trust identity headers from the gateway itself."

---

## Rate Limiting That Holds Up

### Q5: Why rate limit at all — isn't that just annoying users?

**How to Answer:**

"Rate limiting is how I protect a shared system from one caller, whether they're malicious or just buggy. One client in a retry loop can take down the database for everyone if nothing says stop. Limits also make capacity predictable, because I know the worst case each client can generate. And for paid APIs, the limit is the product — free and paid tiers are just different numbers. Done well, normal users never notice it; only runaway traffic hits the wall. My line: rate limiting isn't punishment, it's fairness plus a safety valve."

**Key Point:** "Rate limits protect everyone from one runaway caller and make capacity predictable."

---

### Q6: Token bucket vs fixed window vs sliding window — which do you pick?

**How to Answer:**

"Fixed window is simplest — say 100 requests per minute — but it has a burst problem at the boundary, where 100 at the end of one minute plus 100 at the start of the next is really 200 in a few seconds. Sliding window fixes that by looking back over the last minute properly, at the cost of more bookkeeping. Token bucket is my usual pick: tokens refill at a steady rate, each request spends one, and the bucket size lets short bursts through. That matches real traffic, which is bursty but should average out. My line: token bucket by default, because it allows bursts and still caps the average."

**Key Point:** "Token bucket allows short bursts while capping the average rate."

---

### Q7: Where do you count requests when you have many gateway instances?

**How to Answer:**

"If each gateway instance counts on its own, the real limit becomes the limit times the number of instances, which is useless. So the counters usually live in a shared store like Redis, and every instance checks and increments there. The important detail is doing it atomically — a Lua script or a single increment with expiry — otherwise two instances can both read '99' and both let the request through. The trade-off is a network hop per request and Redis becoming critical, so I keep timeouts tiny and decide in advance whether to fail open or closed. My line: shared atomic counters, or the limit is just a suggestion."

```lua
-- Atomic token-bucket check in Redis: refill, then spend if a token is available
local tokens = tonumber(redis.call('GET', KEYS[1]) or ARGV[1])
if tokens < 1 then return 0 end
redis.call('SET', KEYS[1], tokens - 1, 'EX', ARGV[2])
return 1
```

**Key Point:** "Shared, atomic counters in Redis — per-instance counting multiplies the limit."

---

### Q8: What do you limit on — IP, API key, user, or endpoint?

**How to Answer:**

"It depends on who I'm protecting against. IP limits stop crude abuse, but a whole office or mobile carrier can sit behind one NAT address, so IP-only limits punish innocent users. API key or user limits are fairer for known clients, and they're what paid tiers need. I also limit per endpoint, because a cheap health check and an expensive report export shouldn't cost the same — I weight heavy endpoints more. In practice I layer them: a generous IP ceiling for abuse, then tighter per-key and per-endpoint limits. My line: layer the keys, and charge more for expensive endpoints."

**Key Point:** "Layer IP, API-key, and per-endpoint limits; weight expensive endpoints higher."

---

### Q9: What should a rate-limited client actually receive?

**How to Answer:**

"A clear 429 Too Many Requests, with headers that tell the client how to behave. I include the limit, how much is left, and when it resets — the standard `RateLimit` headers — plus `Retry-After` so a well-behaved client backs off instead of hammering. The body should be a small, stable error shape, not an HTML page. And on my side I log and metric every 429 by client, because a sudden spike is either an attack or a client's bug I should tell them about. My line: 429 plus honest headers, so good clients can self-correct."

```http
HTTP/1.1 429 Too Many Requests
RateLimit-Limit: 100
RateLimit-Remaining: 0
RateLimit-Reset: 42
Retry-After: 42
```

**Key Point:** "Return 429 with limit, remaining, reset, and Retry-After headers."

---

## Failure, Security & Operations

### Q10: The gateway or Redis goes down — fail open or fail closed?

**How to Answer:**

"I decide per endpoint, before the incident, not during it. For a public read API, failing open — letting traffic through without limits — is usually better than taking the whole product down because Redis blinked. For login attempts, password resets, or anything where the limit is the security control, I fail closed, because unlimited attempts is the attack. Either way the gateway needs short timeouts to Redis so a sick counter store doesn't add seconds to every request. And I alert on it, because silently running without limits is how a small outage becomes a big one. My line: fail open for availability, fail closed where the limit is the security."

**Key Point:** "Fail open for reads, fail closed where the limit itself is the security control."

---

### Q11: How do you stop retries from making an overload worse?

**How to Answer:**

"Retries are where small problems become outages. If a client retries instantly, three times, with no jitter, my traffic multiplies exactly when the backend is least able to take it. So I ask clients to retry only on 429 and 5xx, with exponential backoff and jitter, and to respect `Retry-After`. On my side, the gateway can cap concurrent requests per client and shed load early with a fast 429 or 503 instead of queueing everything until it times out. Fast rejection is kinder than slow timeouts, because the client can back off sooner. My line: backoff with jitter on the client, fast load-shedding on the gateway."

**Key Point:** "Exponential backoff with jitter, plus fast load-shedding instead of slow queues."

---

### Q12: How do you version APIs and roll out gateway changes safely?

**How to Answer:**

"I version in the path or a header — `/v1/orders` is the boring option clients understand — and the gateway routes each version to the right service version, so old clients keep working while new ones move. For gateway config itself, I treat it like code: reviewed, versioned in Git, and rolled out gradually, because one bad route can blackhole every API at once. I watch per-route error rate and latency during the rollout and keep the previous config one revert away. And I never break a published version silently; deprecate with a date and headers first. My line: route versions at the gateway, ship gateway config like code, roll out slowly."

**Key Point:** "Version in the path, gateway config in Git, gradual rollout with a fast revert."

---

*One front door, honest limits, and failure modes decided before the incident — that's the whole topic in one sentence.*
