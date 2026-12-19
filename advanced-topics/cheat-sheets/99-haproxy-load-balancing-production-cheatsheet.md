# HAProxy & Load Balancing in Production — Cheat Sheet

## The one-liner

A load balancer hides backend **churn and failure** behind one stable endpoint — traffic policy lives in one place.

## L4 versus L7

| | L4 | L7 |
|---|---|---|
| Sees | IPs, ports, TCP | HTTP paths, headers, cookies |
| Can do | Fast forwarding, any protocol | Path routing, stickiness, retries |
| Cost | Cheap | More CPU, more config |
| Pick for | Databases, gRPC, raw TCP | Web/API traffic needing HTTP decisions |

## Algorithms

| Algorithm | Use when |
|---|---|
| `roundrobin` | Uniform requests, identical backends |
| `leastconn` | Uneven request cost — the usual right answer |
| `source` (IP hash) | Only when stickiness is unavoidable; NAT skews it |
| weights | Mixed backend sizes |

## Config skeleton

```haproxy
global
    maxconn 10000
    stats socket /run/haproxy/admin.sock mode 660 level admin

defaults
    mode http
    timeout connect 5s
    timeout client  30s
    timeout server  30s
    option httplog

frontend web
    bind *:443 ssl crt /etc/haproxy/certs/site.pem
    default_backend api_pool

backend api_pool
    balance leastconn
    option httpchk GET /healthz
    http-check expect status 200
    server api1 10.0.1.11:8080 check inter 2s fall 3 rise 2 maxconn 200
    server api2 10.0.1.12:8080 check inter 2s fall 3 rise 2 maxconn 200
```

## Health checks

- HTTP check on a real `/healthz`, not just TCP port-open.
- Not so deep that one slow dependency downs every backend at once.
- `inter` probe interval, `fall` failures to leave, `rise` successes to return.
- Flapping is worse than slightly slow detection.

## Deploys without drops

1. Set server to **drain** — no new connections, existing ones finish.
2. Wait for connection count to reach zero.
3. Stop/upgrade, health-check, set ready.
4. One backend at a time.

```bash
echo "set server api_pool/api1 state drain" | socat stdio /run/haproxy/admin.sock
echo "set server api_pool/api1 state ready" | socat stdio /run/haproxy/admin.sock
echo "show stat" | socat stdio /run/haproxy/admin.sock
```

## TLS

- Terminate at HAProxy: certs in one place, headers visible for routing.
- Forward `X-Forwarded-For` and `X-Forwarded-Proto` or app logs/redirects break.
- Renewal must reload HAProxy; test the reload, not just the renewal.
- Re-encrypt to backends only when compliance demands it.

## Making HAProxy itself HA

- Pair of nodes + **keepalived** (VRRP) holding a virtual IP.
- Fail over on HAProxy process health, not just machine health.
- On cloud, prefer the managed ALB/NLB when the shape fits.

## Status codes that matter

| Code | Means | First check |
|---|---|---|
| 502 | Backend closed/garbage response | App crash, keep-alive mismatch |
| 503 | No healthy backend | Health checks, all backends down |
| 504 | Backend too slow, server timeout | Slow query, overloaded backend |

## Metrics to watch

- Queue length/time — rising queue = backend capacity problem.
- Response time vs queue time — whose problem it is.
- Sessions per backend — imbalance or a sticky hot spot.
- Health transitions — flapping backends.
- 5xx split by backend — one bad server or all of them.

## Traps

- Stickiness hiding stateful backends — externalise session state instead.
- No timeouts set on purpose — the classic HAProxy incident.
- Slow-but-up backend passing health checks — `leastconn` + `maxconn` contain it.
- Single HAProxy node — you balanced everything except the balancer.
