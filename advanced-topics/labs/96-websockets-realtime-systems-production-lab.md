# WebSockets & Realtime Systems in Production — Hands-On Lab

Nine drills that turn realtime answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need Docker and Python 3. Nothing here touches production — local sockets only.

```bash
docker run -d --name ws-lab-redis -p 6379:6379 redis:7
docker exec ws-lab-redis redis-cli PING   # expect PONG
pip install websockets redis   # in a scratch venv
```

---

## Exercise 1: Watch the upgrade handshake

**Goal:** See the HTTP-to-WebSocket switch from Q3 with your own eyes.

**Steps:** Run a tiny echo server, then connect with verbose logging.

```python
# server.py
import asyncio, websockets
async def echo(ws):
    async for msg in ws:
        await ws.send(f"echo: {msg}")
asyncio.run(websockets.serve(echo, "localhost", 8765))
```

```bash
python3 -c "
import asyncio, websockets, logging
logging.basicConfig(level=logging.DEBUG)
async def main():
    async with websockets.connect('ws://localhost:8765') as ws:
        await ws.send('hello'); print(await ws.recv())
asyncio.run(main())"
```

**What you should see:** A GET with `Upgrade: websocket`, a `101 Switching Protocols` reply, then frames. No HTTP after that.

**Why it matters:** You can describe the handshake from a log you actually read.

---

## Exercise 2: Kill a quiet connection with an idle timeout

**Goal:** Feel why heartbeats exist (Q4).

**Steps:** Connect, send nothing, and watch how long the connection survives through a proxy or with a short server ping timeout. Then enable `ping_interval=20` on the server and repeat.

**What you should see:** Without pings, something eventually closes the idle socket. With pings, it stays up and dead peers get detected.

**Why it matters:** "Heartbeat faster than the idle timeout" becomes a number you measured.

---

## Exercise 3: Count your file descriptors

**Goal:** Find your real connection ceiling (Q5).

**Steps:**

```bash
ulimit -n
ss -tn state established | wc -l
ls /proc/$(pgrep -f server.py)/fd | wc -l
```

Open 200 idle client connections from a script and re-run the fd count.

**What you should see:** Roughly one new fd per connection. Compare against `ulimit -n` — that's your hard cap.

**Why it matters:** You can answer "what limits connections" with your own numbers.

---

## Exercise 4: Two servers, one Redis bus

**Goal:** Build the Q7 fan-out pattern in miniature.

**Steps:** Run two echo servers on ports 8765 and 8766. Each subscribes to a Redis channel `room:general` and forwards bus messages to its local sockets; messages received from a socket get published to Redis instead of echoed directly.

```bash
docker exec ws-lab-redis redis-cli SUBSCRIBE room:general
# in another terminal:
docker exec ws-lab-redis redis-cli PUBLISH room:general "hello from the bus"
```

**What you should see:** A message sent to a client on server one appears on a client connected to server two.

**Why it matters:** This is the whole scaling story: sockets local, messages on the bus.

---

## Exercise 5: Break it with a slow consumer

**Goal:** See unbounded buffering hurt (Q8).

**Steps:** Connect a client that never reads. Have the server send it a large message every 100 ms. Watch server memory with `top` or `ps`.

**What you should see:** Memory climbs as the outbound buffer grows. Now add a bounded queue with a drop policy and repeat — memory stays flat.

**Why it matters:** You can explain backpressure as something you watched, not read.

---

## Exercise 6: Reconnect storm, then jitter

**Goal:** Simulate the Q9 thundering herd.

**Steps:** Connect 200 clients. Kill and restart the server. Have clients reconnect immediately and count connection attempts per second. Then add exponential backoff with random jitter and repeat.

**What you should see:** Without jitter, one giant spike. With jitter, attempts spread over seconds.

**Why it matters:** "Jittered reconnect" is now a graph you produced yourself.

---

## Exercise 7: Missed-message replay

**Goal:** Implement the Q10 catch-up in miniature.

**Steps:** Give each message a sequence number and store the last 100 in a Redis list. Disconnect a client, send 5 messages, reconnect the client with its last-seen sequence, and replay only the gap.

```bash
docker exec ws-lab-redis redis-cli RPUSH room:general:history "41:hello"
docker exec ws-lab-redis redis-cli LRANGE room:general:history -5 -1
```

**What you should see:** The reconnected client receives exactly the missed messages, no duplicates, no full history dump.

**Why it matters:** "The store remembers, the socket delivers" — you built both halves.

---

## Exercise 8: Drain before deploy

**Goal:** Practise the Q9 graceful shutdown.

**Steps:** With clients connected, make the server stop accepting new connections, send a close frame with code 1001 (going away), and exit after a short grace period. Clients should reconnect to the second server from Exercise 4.

**What you should see:** No error storm; clients land on the surviving server and keep working.

**Why it matters:** Deploys that don't look like outages are a senior-level answer.

---

## Exercise 9: Dashboard the four signals

**Goal:** Instrument Q11's metrics.

**Steps:** Log every 5 seconds: active connections, messages sent, reconnects seen, and open fds. Run the Exercise 6 storm and watch the numbers move.

**What you should see:** Connection count craters and recovers; reconnect rate spikes; fds track connections.

**Why it matters:** You can name what you'd alert on, and what normal looks like.
