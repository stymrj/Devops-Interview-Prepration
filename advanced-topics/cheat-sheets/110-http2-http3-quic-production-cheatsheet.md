# HTTP/2, HTTP/3 & QUIC in Production — Cheat Sheet

## The three generations

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP, ~6 conns/host | One TCP connection | QUIC over UDP 443 |
| Requests | One at a time per conn | Multiplexed streams | Multiplexed streams |
| Head-of-line blocking | Per connection | TCP packet loss stalls all streams | Only the affected stream stalls |
| Header compression | None | HPACK | QPACK |
| Handshake | TCP + TLS round trips | TCP + TLS round trips | 1-RTT, 0-RTT on resumption |
| Connection identity | IP:port four-tuple | IP:port four-tuple | Connection ID (survives IP change) |
| Encryption | Optional TLS | TLS in practice (ALPN `h2`) | TLS 1.3 built in, always on |

## Rules that decide interviews

- **HTTP/2 changed framing, not semantics** — methods, status codes and headers are unchanged.
- **Server push is dead** — browsers removed it; use preload hints.
- **TCP head-of-line blocking** is why HTTP/2 still stalls on lossy networks.
- **0-RTT can be replayed** — idempotent requests only.
- **Alt-Svc advertises h3; DNS HTTPS records pre-advertise it.** Fallback to HTTP/2 is silent.
- **UDP 443 must be open** — corporate firewalls blocking it cause invisible fallback.
- **Load balancers route QUIC by connection ID**, or terminate QUIC at the edge.
- **QPACK exists because HPACK assumed ordered delivery.**

## Commands

```bash
curl -s -o /dev/null -w '%{http_version}\n' https://example.com  # negotiated version
curl -sI --http2 https://example.com | head -1                   # force HTTP/2
curl -sI --http3-only https://example.com | head -1              # force HTTP/3 (if built in)
curl -sI https://example.com | grep -i alt-svc                  # h3 advertisement
dig +short HTTPS example.com                                     # DNS h3 advertisement
sudo tcpdump -ni any udp port 443 -c 20                          # QUIC packets (encrypted)
openssl s_client -connect example.com:443 -alpn h2 </dev/null    # ALPN negotiation
```

## Failure patterns

| Symptom | Likely cause |
|---|---|
| "HTTP/3 enabled" but no h3 traffic | UDP 443 blocked, or Alt-Svc missing |
| h3 works in office, not for some users | Their network blocks/throttles UDP; silent fallback |
| First visit always HTTP/2 | No DNS HTTPS record; Alt-Svc only learned after visit one |
| Edge CPU jumped after enabling h3 | User-space QUIC; check GSO/GRO offloads, scale terminators |
| Load balancer drops migrated connections | Routing on four-tuple instead of connection ID |
| Duplicate non-idempotent requests | 0-RTT replay — restrict early data to idempotent requests |

## Rollout checklist

1. Terminate QUIC at the edge/CDN; origin stays HTTP/2 or HTTP/1.1.
2. Confirm UDP 443 open end to end, no rate limiting.
3. Advertise with Alt-Svc (and DNS HTTPS records where supported).
4. Dashboards split by negotiated protocol: share, latency, errors, fallback rate.
5. Watch terminator CPU; rollback = remove the advertisement.
