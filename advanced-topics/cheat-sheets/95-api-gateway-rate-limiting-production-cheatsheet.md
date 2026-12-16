# API Gateway & Rate Limiting in Production — Cheat Sheet

## Gateway vs neighbours

| Component | Job |
|---|---|
| Load balancer | Spread traffic across healthy instances |
| Ingress | Route outside HTTP traffic into the cluster |
| API gateway | API policy: routes, keys, quotas, versions, transforms |

## What goes where

| Gateway | Service |
|---|---|
| Routing, TLS termination | Business rules |
| Caller authentication (token valid?) | Resource authorisation (may you refund this?) |
| Rate limiting, size limits | Anything needing domain data |
| Access logging | — |

## Auth rule

- Gateway validates token signature/expiry/issuer, passes verified identity onward.
- Service trusts identity headers **only** from the gateway — enforce with NetworkPolicy or mTLS.
- Authorisation for the actual resource still happens in the service.

## Rate limiting algorithms

| Algorithm | Behaviour | Watch out |
|---|---|---|
| Fixed window | N per clock window | 2x burst across the boundary |
| Sliding window | N over trailing window | More bookkeeping |
| Token bucket | Steady refill, bucket allows bursts | Default pick |
| Leaky bucket | Smooths output to fixed rate | Adds queueing delay |

## Counting at scale

- Shared counters (Redis), checked and spent **atomically** (Lua script / single op).
- Per-instance counting = limit × instances = no limit.
- Tiny timeouts to the counter store; decide fail mode in advance.

## Limit keys (layer them)

| Key | Protects against | Caveat |
|---|---|---|
| IP | Crude abuse | NAT: offices/carriers share one IP |
| API key / user | Known-client fairness, paid tiers | Needs auth first |
| Endpoint (weighted) | Expensive paths | Charge heavy endpoints more tokens |

## The 429 response

```http
HTTP/1.1 429 Too Many Requests
RateLimit-Limit: 100
RateLimit-Remaining: 0
RateLimit-Reset: 42
Retry-After: 42
```

- Small stable JSON error body, never an HTML page.
- Metric + log 429s by client — spike = attack or client bug.

## Failure modes

| Situation | Choice |
|---|---|
| Counter store down, public reads | Fail open (availability wins) |
| Counter store down, login / password reset | Fail closed (limit is the security) |
| Backend overloaded | Shed fast (429/503), don't queue into timeouts |
| Client retries | Exponential backoff + jitter, respect `Retry-After` |

## Versioning & rollout

- Version in path (`/v1/orders`); gateway routes versions to service versions.
- Gateway config is code: Git, review, gradual rollout, one-revert rollback.
- Deprecate with a date + headers; never break a published version silently.
