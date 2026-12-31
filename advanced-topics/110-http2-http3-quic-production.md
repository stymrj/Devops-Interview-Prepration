# HTTP/2, HTTP/3 & QUIC in Production Interview Preparation Guide

*How to Answer HTTP/2, HTTP/3 and QUIC Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. Why the protocol version matters
2. HTTP/2 in production
3. HTTP/3 and QUIC
4. Operating and debugging it

---

## Why the protocol version matters

### Q1: What problem did HTTP/2 actually solve over HTTP/1.1?

**How to Answer:**

"HTTP/1.1 basically sends one request at a time per connection, so browsers open around six connections per host and still queue behind slow responses. Teams worked around that with domain sharding, spriting and bundling everything into one file. HTTP/2 lets many requests share one connection at the same time, so those hacks mostly stop helping and can even hurt. The semantics stayed the same — same methods, status codes and headers — only the wire format changed."

**Key Point:** "HTTP/2 changed the transport framing, not HTTP itself."

---

### Q2: How does HTTP/2 multiplexing work?

**How to Answer:**

"I think of it as one TCP connection carrying many numbered streams, and each stream is one request-response exchange. Messages are chopped into binary frames — HEADERS, DATA, SETTINGS, PING — and frames from different streams interleave on the wire. Each side advertises flow-control windows so one fast stream cannot flood a slow reader. Prioritisation exists on paper, but in practice I rely on the server and browser heuristics rather than tuning it by hand."

```bash
curl -sI --http2 https://example.com | head -1
# HTTP/2 200
```

**Key Point:** "Streams interleave as frames on one connection; flow control keeps them fair."

---

## HTTP/2 in production

### Q3: What is HPACK, and why do people mention server push as a trap?

**How to Answer:**

"HPACK compresses headers using a shared dynamic table plus Huffman coding, which matters because headers repeat on every request and cookies make them fat. The table is stateful per connection, so both sides must stay in sync. Server push was the other headline feature, but browsers removed support for it — pushed resources were often already cached and wasted bandwidth. If an interviewer asks, I say push is dead and I use preload hints instead."

**Key Point:** "HPACK earns its keep; server push did not."

---

### Q4: If HTTP/2 multiplexes, why can one lost packet still stall everything?

**How to Answer:**

"Because underneath, it is still one TCP byte stream, and TCP delivers bytes strictly in order. If one packet is lost, every stream's frames behind it wait for the retransmission, even though they are independent requests. That is transport-level head-of-line blocking, and it bites hardest on lossy mobile networks. It is exactly the problem QUIC was designed to remove."

**Key Point:** "HTTP/2 fixed application-level blocking; TCP reintroduced it one layer down."

---

## HTTP/3 and QUIC

### Q5: What is QUIC, in one breath?

**How to Answer:**

"QUIC is a transport protocol built on UDP that folds in what TCP plus TLS used to do, with TLS 1.3 encryption built into the handshake. A fresh connection takes one round trip, and a resumed one can send data immediately with 0-RTT. I am careful with 0-RTT though, because that early data can be replayed, so only idempotent requests belong there. HTTP/3 is simply HTTP semantics mapped onto QUIC streams."

```bash
curl -sI --http3-only https://cloudflare.com | head -1
# HTTP/3 200
```

**Key Point:** "QUIC is TCP plus TLS, rebuilt over UDP with encryption by default."

---

### Q6: How does QUIC fix head-of-line blocking and connection migration?

**How to Answer:**

"Each QUIC stream has its own delivery, so a lost packet stalls only the stream it belonged to while others keep flowing. Connections are identified by a connection ID instead of the IP-and-port four-tuple, so when a phone moves from Wi-Fi to mobile data, the same connection survives the address change. That migration is a real user-facing win on flaky networks. The trade-off is that load balancers can no longer route purely on the four-tuple."

**Key Point:** "Independent streams plus connection IDs are QUIC's two structural wins."

---

### Q7: How does a client know HTTP/3 is available?

**How to Answer:**

"Usually the server advertises it on an HTTP/2 or HTTP/1.1 response with an Alt-Svc header saying h3 is listening on UDP 443, and the browser remembers that for next time. DNS HTTPS records can advertise it up front, which avoids the first-visit penalty. If UDP is blocked or the attempt fails, the client silently falls back to HTTP/2 over TCP. That fallback is why rollout is low-risk — but also why I must measure how often it happens."

```bash
curl -sI https://cloudflare.com | grep -i alt-svc
dig +short HTTPS cloudflare.com
```

**Key Point:** "Alt-Svc advertises, HTTPS records pre-advertise, and fallback hides failures."

---

### Q8: What changes for firewalls and load balancers with HTTP/3?

**How to Answer:**

"The first thing I check is UDP 443, because plenty of corporate firewalls and older middleboxes still block or throttle UDP, and users then fall back without anyone noticing. At the load balancer, I need QUIC-aware routing — connection-ID based — or I terminate QUIC at the edge and speak HTTP/2 or HTTP/1.1 to the origin. Terminating at the edge is the common pattern and keeps the backend unchanged. I also watch for UDP rate limiting that quietly kills the benefit."

```bash
sudo tcpdump -ni any udp port 443 -c 20
```

**Key Point:** "Open UDP 443, route by connection ID, or terminate QUIC at the edge."

---

### Q9: QPACK vs HPACK — what changed and why?

**How to Answer:**

"HPACK assumes ordered delivery, so one lost header block stalls decoding of everything after it. QPACK redesigns header compression for QUIC's independent streams, with encoder and decoder streams and a bounded number of blocked streams. It deliberately allows some references to be unresolved rather than blocking the whole connection. I do not tune it by hand, but I can explain why HPACK could not just be reused."

**Key Point:** "QPACK exists because HPACK assumed TCP's ordered delivery."

---

## Operating and debugging it

### Q10: How do you debug HTTP/3 when curl and tcpdump show encrypted UDP?

**How to Answer:**

"First I confirm which protocol actually ran, because silent fallback makes 'we enabled HTTP/3' a meaningless claim. I split metrics by negotiated protocol — request count, latency and error rate for h2 versus h3 — and check the Alt-Svc advertisement is present. For deep dives I use qlog from the server or browser net-export, since packet captures only show encrypted QUIC frames. Browser developer tools also show the protocol per request, which settles most arguments quickly."

```bash
curl -s -o /dev/null -w '%{http_version} %{time_total}s\n' https://cloudflare.com
```

**Key Point:** "Measure the negotiated protocol; qlog replaces packet-capture reading."

---

### Q11: When does HTTP/3 actually help, and when is it not worth it?

**How to Answer:**

"It helps most where round trips are expensive or loss is common — mobile users, long-haul traffic, many small requests on one connection. Inside a datacentre, with sub-millisecond round trips and no loss, the gain is tiny and HTTP/2 is usually fine. QUIC also costs more CPU because it runs in user space, though UDP offloads like GSO and GRO narrow that gap. My honest answer is to enable it at the edge where a CDN absorbs the cost, and measure before building it myself."

**Key Point:** "HTTP/3 pays off on lossy, high-latency paths — not inside the datacentre."

---

### Q12: How would you roll out HTTP/3 safely?

**How to Answer:**

"I start at the edge or CDN, keep HTTP/2 fully working as the fallback, and advertise h3 with Alt-Svc only after UDP 443 is confirmed open end to end. Then I watch the h3 share of traffic, fallback rate, latency by protocol and CPU on the terminators. Rollback is simply removing the advertisement, which drains clients back to HTTP/2 without a deploy. I also check amplification protections — QUIC limits unvalidated responses — so the new UDP service does not become a reflection risk."

**Key Point:** "Advertise last, measure fallback, and rollback is removing Alt-Svc."
