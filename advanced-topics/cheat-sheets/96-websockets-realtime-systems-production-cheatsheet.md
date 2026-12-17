# WebSockets & Realtime Systems in Production — Cheat Sheet

## Pick the transport

| Option | Direction | Pick when |
|---|---|---|
| Polling | Client asks repeatedly | Updates are rare, simple wins |
| Long polling | Held request, then re-ask | Legacy clients, low volume |
| Server-sent events | Server → client stream | Feeds, notifications, dashboards |
| WebSocket | Two-way, one connection | Chat, collaboration, multiplayer |

## Handshake & auth

- Starts as HTTP GET with `Upgrade: websocket` → `101 Switching Protocols`, then frames.
- Authenticate at the handshake; browsers can't set custom headers, so cookie or short-lived ticket.
- Authorise every room/channel join after connecting — handshake auth is not room auth.
- Tickets in URLs land in logs: short-lived, single-purpose.

## Keeping connections alive

- Heartbeat ping/pong every 20–30 s.
- Load balancer idle timeout must be **longer** than the heartbeat gap.
- Heartbeats also detect dead peers (half-open sockets).

## What caps one server

| Resource | Check |
|---|---|
| File descriptors | `ulimit -n`, `ls /proc/<pid>/fd \| wc -l` |
| Memory per connection | Measure idle + active mix, not just storms |
| Ephemeral ports | Matters on proxies/clients making outbound conns |
| CPU | Usually last, unless message rate is huge |

## Scaling pattern

- Sockets pin to the server that accepted them — no sticky-session config needed for that.
- Shared state stays out of the individual server.
- Pub/sub backbone routes messages: Redis (simple), NATS/Kafka (durability, ordering).
- Each server subscribes for its local sockets; only the holder writes to the socket.

## Backpressure

- Bounded outbound queue per connection — never unbounded buffering.
- Decide the drop policy in advance: drop + resync (chat), latest-only (dashboards).
- One slow consumer must never block or OOM everyone else.

## Deploys & disconnects

- Drain: stop new connections, close with a reconnect hint (e.g. 1001), grace period.
- Roll a few servers at a time, never the whole fleet.
- Client reconnect: exponential backoff **with jitter** or you get a thundering herd.
- Missed messages: sequence numbers + stored history + replay the gap; dedupe by ID.
- Gap too old → fresh snapshot instead of endless replay.

## Monitor these

1. Active connections per server + rate of change (sudden drop = outage).
2. Publish-to-socket delivery latency.
3. Reconnect rate.
4. File descriptor usage vs limit.
5. Abnormal close codes (proxy/balancer changes show up here).

## Build vs buy

- Managed (Pusher, Ably, API Gateway WebSocket APIs): connection scaling, fan-out, presence handled.
- Cost: per connection/message; less control.
- Build your own when scale or control genuinely forces it — you own draining, backpressure, 3 a.m. storms.
