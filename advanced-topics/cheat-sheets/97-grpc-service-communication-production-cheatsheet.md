# gRPC & Service-to-Service Communication in Production — Cheat Sheet

## Pick the protocol

| Option | Pick when |
|---|---|
| REST / JSON | Public APIs, browsers, partners, cacheable resources |
| gRPC | Internal services, frequent calls, contract must be checked at build time |
| Events / queues | Facts that must survive — orders placed, payments captured |

## Protobuf rules

- Field **numbers** are the wire identity; names are labels.
- Adding fields: safe. Old clients ignore unknown fields.
- Removing a field: `reserved` its number **and** name. Never reuse.
- Changing a type or number: breaking. New package version (`orders.v2`) instead.
- Gate it in CI: `buf lint` + `buf breaking --against '.git#branch=main'`.

## Call types

| Type | Shape | Use for |
|---|---|---|
| Unary | 1 request → 1 response | Default, ~90% of calls |
| Server streaming | 1 → many | Search results, log tails, big exports |
| Client streaming | many → 1 | Chunked uploads, telemetry batches |
| Bidirectional | many ↔ many | Real conversations; reach for it last |

## HTTP/2 traps

- Many calls multiplex over **one** TCP connection.
- L4 load balancer pins that connection to one backend — scaling out does nothing.
- Fix: client-side load balancing or an L7 proxy (Envoy) that sees streams.
- TCP head-of-line blocking: one lost packet stalls every stream on the connection.
- Set max connection age so clients recycle onto new pods after deploys.

## Deadlines & retries

- Deadline = absolute budget that **propagates**; downstream sees only what's left.
- Every outbound call gets a deadline, sized from real p99.
- Retry only idempotent calls (or writes with an idempotency key).
- Retry transient codes (`UNAVAILABLE`), never `INVALID_ARGUMENT`.
- Backoff **with jitter**, cap attempts and total time, keep a retry budget.

## Status codes worth knowing

| Code | Means | Typical response |
|---|---|---|
| `UNAVAILABLE` | Backend down / connection refused | Retry with backoff |
| `DEADLINE_EXCEEDED` | Budget ran out | Check downstream latency, don't blind-retry |
| `RESOURCE_EXHAUSTED` | Overloaded / rate limited | Shed load, back off hard |
| `INVALID_ARGUMENT` | Bad request | Fix the caller, never retry |
| `UNAUTHENTICATED` / `PERMISSION_DENIED` | Identity / authz failure | Check certs and per-method policy |

## Security

- TLS everywhere; **mTLS** inside so both sides prove identity.
- Authorise per method from the certificate identity (SPIFFE / service account).
- User identity rides in metadata (JWT from the edge) — not a substitute for service identity.

## Observability

- Interceptors: per-method rate, errors **by status code**, duration histograms.
- OpenTelemetry context propagates in metadata — one trace across the chain.
- Log method + status + duration; never full bodies with personal data.
- Debug with `grpcurl` + reflection (non-prod); standard health protocol for k8s probes.

## Failure defence

1. Deadlines — bound every wait.
2. Circuit breaker — stop calling a dead dependency for a while.
3. Bulkheads — one dependency can't eat every worker.
4. Load shedding — reject fast with `RESOURCE_EXHAUSTED` instead of timing out everything.
5. Graceful drain on shutdown — finish in-flight, refuse new.
