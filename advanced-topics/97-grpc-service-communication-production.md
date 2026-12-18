# gRPC & Service-to-Service Communication in Production Interview Preparation Guide

*How to Answer gRPC Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [Why gRPC, and What It Costs](#why-grpc-and-what-it-costs)
2. [Running It in Production](#running-it-in-production)
3. [Failure Modes & Operations](#failure-modes--operations)

---

## Why gRPC, and What It Costs

### Q1: When do you pick gRPC over REST for service-to-service calls?

**How to Answer:**

"I pick gRPC when both sides are mine, the calls are frequent, and the contract changes often enough that I want it checked at compile time. The `.proto` file is the contract, and generated clients mean a renamed field breaks the build, not production at 2 a.m. It's also binary over HTTP/2, so payloads are smaller and one connection carries many calls. For public APIs or anything a browser or a partner consumes, I still default to REST because it's easier to debug and cache. My line: gRPC inside the house, REST at the front door."

**Key Point:** "gRPC for internal, high-volume, contract-heavy calls; REST for public and browser-facing APIs."

---

### Q2: What does Protocol Buffers actually buy you, and what's the catch?

**How to Answer:**

"Protobuf encodes fields by number, not by name, so the wire format is compact and fast to parse. That number is the real identity of a field — I can rename the field in the `.proto` safely, but I can never reuse a retired number for something new. That's why I reserve deleted numbers instead of just removing them. The catch is readability: a raw payload is binary, so I need `grpcurl` or reflection to inspect it, unlike curling JSON. My line: field numbers are forever, names are just labels."

```proto
message Order {
  string id = 1;
  int64 total_paise = 2;
  // string coupon = 3;  // deleted — never reuse 3
  reserved 3;
  reserved "coupon";
}
```

**Key Point:** "Field numbers are the contract; reserve deleted ones, never recycle them."

---

### Q3: How do the four gRPC call types differ, and when do you use streaming?

**How to Answer:**

"Unary is the normal request-response, and honestly it's ninety percent of what I ship. Server streaming fits when the answer is a long list — search results, log tails, a big export — because the client starts reading before the server finishes. Client streaming is the mirror, like uploading chunks or sending telemetry batches. Bidirectional streaming is a real conversation, and I reach for it last because flow control and half-closed states get tricky to reason about. My line: unary by default, streaming when the data genuinely arrives over time."

**Key Point:** "Unary by default; stream only when data really flows over time."

---

### Q4: Why does HTTP/2 matter here, and what breaks because of it?

**How to Answer:**

"HTTP/2 multiplexes many calls over one TCP connection, so gRPC clients keep a long-lived connection instead of paying a handshake per request. The trap is load balancing: a layer-4 balancer sees one connection and pins all my calls to one backend pod, so scaling out does nothing. I fix that with client-side load balancing or a layer-7 proxy like Envoy that understands HTTP/2 streams. The other catch is head-of-line blocking at the TCP layer — one lost packet stalls every stream on that connection. My line: multiplexing is great until one connection becomes one hot backend."

**Key Point:** "One HTTP/2 connection multiplexes calls — balance at L7 or client-side, not L4."

---

## Running It in Production

### Q5: How do deadlines work, and why do you insist on them?

**How to Answer:**

"A deadline is an absolute time budget that travels with the call across services, so if the edge gives me two seconds and I burn one, my downstream only sees the remaining second. Without deadlines, a slow dependency piles up goroutines or threads until my service falls over too — that's how one bad service takes down its callers. I set a deadline on every outbound call, sized from the p99 I actually expect, not a round number I guessed. And when the deadline passes, the server should stop work too, not keep computing an answer nobody will read. My line: no deadline, no call — unbounded waits are outages waiting to happen."

```go
ctx, cancel := context.WithTimeout(ctx, 800*time.Millisecond)
defer cancel()
resp, err := client.GetOrder(ctx, &pb.GetOrderRequest{Id: id})
```

**Key Point:** "Deadlines propagate the remaining budget; every outbound call gets one."

---

### Q6: How do you handle retries without making an outage worse?

**How to Answer:**

"First I only retry calls that are idempotent — reads, or writes carrying an idempotency key the server dedupes on. Then I retry on the right status codes, mainly `UNAVAILABLE`, not on `INVALID_ARGUMENT` where the same request will fail forever. Backoff with jitter is non-negotiable, and I cap total attempts and total time, because retries multiply load exactly when the backend is already struggling. I also watch the retry budget per service, so retries stay a small fraction of total traffic. My line: retries are a loan against a struggling service — small, jittered, and only when safe to repeat."

**Key Point:** "Retry only idempotent calls, on transient codes, with jittered backoff and a budget."

---

### Q7: How do you version a `.proto` API without breaking old clients?

**How to Answer:**

"Protobuf is forgiving if I follow the rules: adding new fields is safe, old clients just ignore them. Removing a field means reserving its number and name, and changing a field's type or number is a breaking change, full stop. For bigger changes I version the package — `orders.v1`, `orders.v2` — and run both until clients migrate, rather than mutating v1 under people's feet. I also run a breaking-change check like `buf breaking` in CI against the main branch, so an accidental break fails the PR. My line: additive changes in place, breaking changes get a new version and a migration window."

```bash
buf lint
buf breaking --against '.git#branch=main'
```

**Key Point:** "Additive is safe, reserve what you remove, and gate it with `buf breaking` in CI."

---

### Q8: How do you secure and authenticate gRPC traffic?

**How to Answer:**

"TLS everywhere, and inside the cluster I prefer mTLS so both sides prove identity, not just the server. The certificate identity — usually a SPIFFE ID or the service account — becomes who the caller is, and I authorise per method from that, not from a header anyone can forge. User identity rides separately in metadata, like a JWT the edge validated, and I never trust it for service-to-service authorisation alone. If a service mesh is present it can handle mTLS for me, but I still want the app to know the caller's identity for authz decisions. My line: mTLS proves which service is calling; metadata says which user it's for."

**Key Point:** "mTLS for service identity and per-method authz; user tokens ride in metadata."

---

### Q9: How do you observe gRPC services — metrics, tracing, logs?

**How to Answer:**

"I use the standard interceptors so every method gets RED metrics for free: request rate, errors by status code, and duration histograms labelled by method. Status codes matter — a spike in `DEADLINE_EXCEEDED` tells a different story than `UNAVAILABLE` or `RESOURCE_EXHAUSTED`. Tracing propagates through metadata automatically with OpenTelemetry, so one trace shows the whole call chain and where the deadline budget went. For logs I log the method, status, and duration on the server side, and I'm careful never to log full request bodies with personal data. My line: per-method metrics split by status code is the dashboard that actually pages me correctly."

**Key Point:** "Interceptors give per-method RED metrics by status code; tracing rides in metadata."

---

## Failure Modes & Operations

### Q10: A downstream is slow and your service starts failing too. What happened?

**How to Answer:**

"That's cascading failure: my threads or goroutines are all parked waiting on the slow dependency, so even healthy requests queue behind them. The fixes are the boring trio — deadlines so waits are bounded, a circuit breaker so I stop calling a dead dependency for a while, and bulkheads so one dependency can't consume every worker I have. Load shedding helps too: rejecting some requests fast with `RESOURCE_EXHAUSTED` beats accepting everything and timing out all of it. My line: bound the wait, break the circuit, and shed load early instead of dying slowly."

**Key Point:** "Deadlines, circuit breakers, and bulkheads stop one slow service from cascading."

---

### Q11: How do you debug a gRPC service when you can't just curl it?

**How to Answer:**

"`grpcurl` is my curl — with server reflection enabled in non-prod, I can list services and call methods with JSON payloads. In production I keep reflection off or restricted, and lean on metrics and traces first, because the binary payload was never the readable part anyway. Health checking is the other tool: gRPC has a standard health protocol, and Kubernetes probes should use it instead of a raw TCP check that passes while the app is wedged. For load balancer issues, I check whether calls are actually spreading across pods or pinned to one. My line: grpcurl plus reflection locally, status-code metrics and traces in prod."

```bash
grpcurl -plaintext localhost:50051 list
grpcurl -plaintext -d '{"id":"123"}' localhost:50051 orders.v1.Orders/GetOrder
```

**Key Point:** "grpcurl and reflection for debugging; standard health protocol for probes."

---

### Q12: How do you roll out a new version of a gRPC service safely?

**How to Answer:**

"Because clients hold long-lived HTTP/2 connections, a deploy doesn't automatically move traffic — old connections keep hitting old pods until they recycle. So I set max connection age on the server, forcing clients to reconnect periodically and pick up new endpoints. Rollouts go gradually with the usual canary checks on error rate by status code, and the proto changes stay additive so old and new binaries interoperate during the overlap. Graceful shutdown matters as well: stop accepting new calls, let in-flight ones finish within a grace period, then exit. My line: recycle connections, keep changes additive, and drain before you die."

**Key Point:** "Max connection age, additive proto changes, and graceful drain make rollouts boring."

---

### Q13: Walk me through designing service communication for an e-commerce backend.

**How to Answer:**

"Say orders, payments, and inventory are separate services. The public edge stays REST for the app and web, and behind it the services talk gRPC with versioned protos and mTLS between them. Every call carries a deadline from the edge budget, retries only on idempotent reads or keyed writes, and a circuit breaker per dependency so a sick payments service doesn't freeze checkout browsing. Anything that must not be lost — order placed, payment captured — I don't do as a synchronous call at all; it goes through events with an outbox, because a deadline expiring mid-payment is exactly the ambiguity I can't afford. Metrics are per-method by status code, traces stitch the chain, and deploys drain with connection recycling. My line: gRPC for fast questions, events for facts that must survive."

**Key Point:** "Synchronous gRPC for questions, events for facts that must not be lost."
