# gRPC & Service-to-Service Communication in Production — Hands-On Lab

Nine drills that turn gRPC answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need Python 3 and `grpcurl`. Nothing here touches production — localhost only.

```bash
python3 -m venv /tmp/grpc-lab && source /tmp/grpc-lab/bin/activate
pip install grpcio grpcio-tools
# grpcurl: https://github.com/fullstorydev/grpcurl/releases
grpcurl --version
```

---

## Exercise 1: Define a contract and generate code

**Goal:** Feel the `.proto` as the source of truth (Q1, Q2).

**Steps:** Write a small `orders.proto` with a `GetOrder` unary method, then generate Python stubs.

```proto
syntax = "proto3";
package orders.v1;
service Orders { rpc GetOrder(GetOrderRequest) returns (Order); }
message GetOrderRequest { string id = 1; }
message Order { string id = 1; int64 total_paise = 2; }
```

```bash
python -m grpc_tools.protoc -I. --python_out=. --grpc_python_out=. orders.proto
ls *_pb2*.py
```

**What you should see:** Generated message and stub files. Rename a field in the `.proto` and regenerate — the code changes, the wire format does not.

**Why it matters:** "Field numbers are forever, names are labels" becomes something you watched happen.

---

## Exercise 2: Break a client on purpose, then fix it the safe way

**Goal:** Learn additive vs breaking changes (Q7).

**Steps:** Delete field 2 from `Order`, regenerate, and call an old server with the new client. Then restore it, reserve a different deleted number instead, and add a brand-new field 3.

**What you should see:** The deleted-field version silently loses data; the additive version works against both old and new servers.

**Why it matters:** You can explain reserved fields from a bug you caused yourself.

---

## Exercise 3: Call it with grpcurl and reflection

**Goal:** Debug without curl (Q11).

**Steps:** Run a tiny server with reflection enabled, list services, and call `GetOrder` with a JSON payload.

```bash
grpcurl -plaintext localhost:50051 list
grpcurl -plaintext -d '{"id":"123"}' localhost:50051 orders.v1.Orders/GetOrder
```

**What you should see:** The service and method list, then a JSON response — no client code written.

**Why it matters:** This is the first tool you will reach for in a real incident.

---

## Exercise 4: Make a deadline fire

**Goal:** See deadline propagation, not just timeouts (Q5).

**Steps:** Add a 2-second sleep in the server handler. Call it with a 500 ms client deadline, then log the remaining time the server sees via `context.time_remaining()`.

**What you should see:** The client gets `DEADLINE_EXCEEDED` fast, and the server can see its budget is already gone.

**Why it matters:** You can explain why the deadline travels with the call instead of restarting per hop.

---

## Exercise 5: Retry safely, then retry dangerously

**Goal:** Feel why idempotency comes first (Q6).

**Steps:** Make the server fail the first two calls with `UNAVAILABLE`, then succeed. Enable a retry policy with backoff and jitter in the client channel config. Then repeat with a non-idempotent "charge" method and watch it execute more than once.

```python
retry_policy = {
  "methodConfig": [{
    "name": [{"service": "orders.v1.Orders"}],
    "retryPolicy": {"maxAttempts": 4, "initialBackoff": "0.1s",
                    "maxBackoff": "1s", "backoffMultiplier": 2,
                    "retryableStatusCodes": ["UNAVAILABLE"]}}]}
```

**What you should see:** Reads recover transparently; the un-keyed write double-executes.

**Why it matters:** "Retry only what's safe to repeat" stops being a slogan.

---

## Exercise 6: Pin all traffic to one backend

**Goal:** Reproduce the HTTP/2 load-balancing trap (Q4).

**Steps:** Run two server instances on different ports behind a simple TCP proxy, send 100 calls from one client channel, and count which instance served them. Then switch the client to a `round_robin` load-balancing policy with both addresses and repeat.

**What you should see:** Through the TCP proxy, one instance takes everything. With client-side round-robin, calls spread evenly.

**Why it matters:** This is the classic "we scaled out and nothing changed" gRPC interview story.

---

## Exercise 7: Stream a big result

**Goal:** Use server streaming where it fits (Q3).

**Steps:** Add a `ListOrders` server-streaming method that yields 1,000 orders with a small delay. Time how long until the client sees the first item versus the last, and compare with a unary version returning one huge list.

**What you should see:** Streaming delivers the first item almost immediately; unary makes the client wait for everything.

**Why it matters:** You can justify streaming with a measured time-to-first-byte, not vibes.

---

## Exercise 8: Turn on TLS and mTLS

**Goal:** Authenticate the caller, not just encrypt (Q8).

**Steps:** Generate a local CA and server/client certificates with `openssl`, start the server with TLS, and call it without a client cert (should fail once mTLS is required), then with one (should succeed).

```bash
openssl req -x509 -newkey rsa:2048 -keyout ca.key -out ca.crt -days 1 -nodes -subj "/CN=lab-ca"
```

**What you should see:** Plain calls rejected, mTLS calls accepted, and the server able to read the client certificate identity.

**Why it matters:** You can explain where service identity comes from in a mesh or without one.

---

## Exercise 9: Drain a server gracefully

**Goal:** Deploy without dropping calls (Q12).

**Steps:** Start a slow streaming call, then stop the server with a grace period (`server.stop(grace=5)` in Python). Watch whether the in-flight call completes and whether new calls are refused. Repeat with `grace=0` and compare.

**What you should see:** With grace, in-flight work finishes and new calls fail fast; without it, everything is cut mid-flight.

**Why it matters:** "Drain before you die" is a deploy behaviour you have now verified.
