# WebSockets & Realtime Systems in Production Interview Preparation Guide

*How to Answer WebSocket and Realtime Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [Why Realtime Is a Different Animal](#why-realtime-is-a-different-animal)
2. [Scaling Connections](#scaling-connections)
3. [Failure, Deploys & Operations](#failure-deploys--operations)

---

## Why Realtime Is a Different Animal

### Q1: When do you actually need WebSockets instead of plain HTTP?

**How to Answer:**

"I reach for WebSockets only when the server genuinely needs to push, often, with low delay — chat, live dashboards, multiplayer state, collaborative editing. If it's just occasional updates, polling or server-sent events are much simpler to run. A WebSocket is a long-lived, two-way connection, so it stays open and both sides can send anytime. That power costs me: every client now holds a connection, memory, and a file descriptor on my server. My line: push has to earn its keep, because stateful connections are the expensive part."

**Key Point:** "WebSockets when the server must push often and fast; otherwise polling or SSE."

---

### Q2: WebSockets vs server-sent events vs long polling?

**How to Answer:**

"Long polling is the old trick: the client asks, the server holds the request until something happens, then the client immediately asks again. Server-sent events are one-way push over plain HTTP — the server streams, the client only listens, and browsers reconnect automatically. WebSockets are full two-way on one connection after an HTTP upgrade handshake. So I pick SSE for feeds and notifications, WebSockets when the client also sends frequently, like chat. My line: one-way push is SSE, two-way conversation is WebSocket."

**Key Point:** "SSE for one-way push, WebSocket for two-way, polling when simple beats fancy."

---

### Q3: How does the WebSocket handshake work, and where does auth fit?

**How to Answer:**

"The client starts with a normal HTTP GET carrying an Upgrade header, and if the server agrees it replies 101 Switching Protocols — after that it's WebSocket frames, not HTTP. Auth has to happen at that handshake, because there's no per-message HTTP header afterwards. In browsers I can't set custom headers on the WebSocket constructor, so the token usually goes in a cookie or a short-lived ticket in the query string. I keep that ticket short-lived and single-purpose, because URLs end up in logs. My line: authenticate the handshake, authorise every room join after it."

```bash
# What the upgrade looks like on the wire
curl -i -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  -H "Sec-WebSocket-Version: 13" https://example.com/ws
# Expect: HTTP/1.1 101 Switching Protocols
```

**Key Point:** "Auth at the handshake with a short-lived ticket; authorise joins per room."

---

### Q4: Why do load balancers break WebSockets if you're not careful?

**How to Answer:**

"Two reasons: idle timeouts and connection draining. A lot of load balancers close connections that look idle after 60 seconds, and a quiet chat socket looks exactly like that. So I send heartbeats — ping/pong frames every 20 to 30 seconds — to keep the connection visibly alive and to detect dead peers. I also check the balancer actually supports long-lived connections and raise its idle timeout above my heartbeat gap. My line: heartbeats keep the socket alive and prove the other end still exists."

**Key Point:** "Heartbeat faster than the balancer's idle timeout, or quiet sockets get cut."

---

## Scaling Connections

### Q5: What actually limits how many connections one server can hold?

**How to Answer:**

"Usually not CPU — it's file descriptors, memory per connection, and ephemeral ports on the client side of any proxy. Each socket is an open file descriptor, so my ulimit and the process limits have to be raised well past my connection target. Then I measure memory per idle connection, because buffers per socket add up fast at a hundred thousand clients. I load test with realistic idle-plus-message mixes, not just connection storms. My line: connections are a resource budget — descriptors and memory first, CPU second."

```bash
# Check the ceiling before blaming the app
ulimit -n
cat /proc/sys/fs/file-max
ss -s   # summary of sockets in use
```

**Key Point:** "File descriptors and per-connection memory cap you before CPU does."

---

### Q6: Do you need sticky sessions for WebSockets?

**How to Answer:**

"Not for the connection itself — once the socket is open, it naturally stays pinned to the server that accepted it. Stickiness only matters if my design assumes a user's state lives on one box, which is exactly what I try to avoid. If connection state is in memory, any server can hold any socket, as long as messages can reach the right server. That's what a pub/sub backbone is for. My line: the socket is sticky by nature; my state shouldn't have to be."

**Key Point:** "Sockets pin themselves; keep shared state out of the individual server."

---

### Q7: How do messages reach a user connected to a different server?

**How to Answer:**

"That's the core scaling problem: user A is on server one, user B is on server two, and A's message has to cross over. I put a pub/sub layer in the middle — Redis pub/sub for simple cases, Kafka or NATS when I need durability and ordering. Each server subscribes to the channels or rooms its local sockets care about, and publishes outgoing messages to the bus. The bus fans out, and only the server holding the recipient actually writes to the socket. My line: servers hold sockets, the bus moves messages between servers."

**Key Point:** "A pub/sub backbone (Redis, NATS, Kafka) routes messages to the server holding the socket."

---

### Q8: How do you handle a slow consumer who can't keep up?

**How to Answer:**

"If I keep buffering for a client on bad network, one slow phone can eat memory for everyone. So every connection gets a bounded outbound queue, and I decide in advance what happens when it fills. For chat I might drop and force a resync; for dashboards I drop stale updates and send only the latest state. What I never do is let the queue grow unbounded or block the sender for everyone else. My line: bounded queues, and a written policy for what gets dropped."

**Key Point:** "Bounded per-connection queues; drop or resync slow consumers, never buffer forever."

---

## Failure, Deploys & Operations

### Q9: How do you deploy new code without dropping every connection?

**How to Answer:**

"A restart drops every socket on that box, and if all clients reconnect at once, I get a thundering herd against the remaining servers. So I drain: stop accepting new connections, send a reconnect hint or close with a code that tells clients to come back, and let them spread across the fleet. Clients need exponential backoff with jitter on reconnect, or the herd just moves. I also roll a few servers at a time, never the whole fleet at once. My line: drain, jittered reconnect, small batches — deploys shouldn't look like an outage."

**Key Point:** "Drain connections, roll in small batches, jitter client reconnects."

---

### Q10: A client disconnects and misses messages. How do they catch up?

**How to Answer:**

"I assume disconnects happen constantly — tunnels, sleep, network switches — so the socket is never my source of truth. Messages get IDs or sequence numbers, they're stored, and on reconnect the client tells me the last one it saw so I can replay the gap. If the gap is too old, I send a fresh snapshot instead of an endless replay. The client also dedupes by message ID, because at-least-once delivery means duplicates are normal. My line: the store remembers, the socket just delivers."

**Key Point:** "Sequence numbers + stored history + replay on reconnect; dedupe by ID."

---

### Q11: What do you monitor on a realtime system?

**How to Answer:**

"Connection count per server and its rate of change, because a sudden drop is my outage signal. Then message latency from publish to socket write, reconnect rate, and queue depth for slow consumers. I also watch file descriptor usage against the limit, since hitting it fails new connections silently-ish. Error close codes matter too — a spike in abnormal closures usually means a balancer or proxy change. My line: connections, latency, reconnects, descriptors — in that order."

```bash
# Quick local sanity while debugging
ss -tn state established | wc -l
ls /proc/$(pgrep -f my-ws-server)/fd | wc -l
```

**Key Point:** "Watch connections, delivery latency, reconnect rate, and descriptor headroom."

---

### Q12: When would you use a managed realtime service instead of running your own?

**How to Answer:**

"When realtime is a feature, not the product. Services like Pusher, Ably, or AWS API Gateway WebSocket APIs handle connection scaling, fan-out, and presence for me. I give up some control and pay per connection and message, which can sting at real scale. But running my own means owning draining, backpressure, and 3 a.m. reconnect storms. My line: buy the plumbing until scale or control genuinely forces me to build it."

**Key Point:** "Managed realtime until scale or control makes building your own worth it."
