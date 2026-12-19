# HAProxy & Load Balancing in Production — Hands-On Lab

Nine drills that turn load-balancing answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need Docker. Everything runs on localhost — nothing touches production.

```bash
mkdir -p /tmp/haproxy-lab && cd /tmp/haproxy-lab
cat > haproxy.cfg <<'EOF'
global
    stats socket /tmp/admin.sock mode 660 level admin

defaults
    mode http
    timeout connect 5s
    timeout client 30s
    timeout server 30s
    option httplog

frontend web
    bind *:8080
    stats uri /stats
    default_backend api_pool

backend api_pool
    balance leastconn
    option httpchk GET /
    server api1 api1:80 check inter 2s fall 3 rise 2
    server api2 api2:80 check inter 2s fall 3 rise 2
EOF
docker network create lb-lab
docker run -d --name api1 --network lb-lab nginx:alpine
docker run -d --name api2 --network lb-lab nginx:alpine
docker exec api1 sh -c 'echo api1 > /usr/share/nginx/html/index.html'
docker exec api2 sh -c 'echo api2 > /usr/share/nginx/html/index.html'
docker run -d --name haproxy --network lb-lab -p 8080:8080 \
  -v "$PWD/haproxy.cfg:/usr/local/etc/haproxy/haproxy.cfg:ro" haproxy:alpine
```

---

## Exercise 1: See balancing happen

**Goal:** Watch requests spread across both backends (Q1, Q3).

**Steps:** Send ten requests through HAProxy.

```bash
for i in $(seq 10); do curl -s localhost:8080; done | sort | uniq -c
```

**What you should see:** Responses from both `api1` and `api2`.

**Why it matters:** "Least-connections spreads work" stops being a slogan — you watched it.

---

## Exercise 2: Kill a backend and watch health checks react

**Goal:** Feel failure leaving rotation (Q6).

**Steps:** Stop `api1`, wait a few seconds, send more requests, then open the stats page.

```bash
docker stop api1
sleep 8
for i in $(seq 6); do curl -s localhost:8080; done
curl -s localhost:8080/stats | grep -o 'api1[^<]*' | head -3
```

**What you should see:** Every response from `api2`; `api1` marked down in stats after `fall 3` failed checks.

**Why it matters:** This is the moment a load balancer earns its keep — no client saw an error.

---

## Exercise 3: Bring it back without a flap

**Goal:** See `rise` protect against a half-ready backend (Q6).

**Steps:** Start `api1` again and poll the stats page every second.

```bash
docker start api1
for i in $(seq 10); do curl -s localhost:8080; sleep 1; done
```

**What you should see:** `api2` answers first; `api1` rejoins only after consecutive successful checks.

**Why it matters:** You can explain rise/fall as anti-flapping, not magic numbers.

---

## Exercise 4: Compare round robin and least-connections

**Goal:** Feel why algorithm choice matters with uneven work (Q3).

**Steps:** Make one backend slow with a delayed endpoint (or pause it briefly with `docker pause`), switch `balance` between `roundrobin` and `leastconn`, restart HAProxy each time, and compare response times under parallel load.

```bash
time (for i in $(seq 20); do curl -s localhost:8080 & done; wait)
```

**What you should see:** Least-connections routes around the slow backend; round robin keeps feeding it.

**Why it matters:** Slow-but-up is the interview trap — you have now reproduced it.

---

## Exercise 5: Drain a backend for a deploy

**Goal:** Remove a server with zero dropped requests (Q7).

**Steps:** Use the runtime socket inside the HAProxy container to set `api1` to drain, send requests, then set it ready again.

```bash
docker exec haproxy sh -c 'echo "set server api_pool/api1 state drain" | socat stdio /tmp/admin.sock' \
  || echo "install socat in the image or use the stats page admin mode"
for i in $(seq 6); do curl -s localhost:8080; done
```

**What you should see:** All new responses from `api2`, no errors, and `api1` shown as draining in stats.

**Why it matters:** Draining is the deploy answer interviewers want — not "kill and retry".

---

## Exercise 6: Break every backend and read the status code

**Goal:** Learn the 502 versus 503 split by causing it (Q13).

**Steps:** Stop both backends, request the page, then start one and request again.

```bash
docker stop api1 api2; sleep 8
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080
docker start api2; sleep 6
curl -s -o /dev/null -w '%{http_code}\n' localhost:8080
```

**What you should see:** `503` with no healthy backend, then `200` once one returns.

**Why it matters:** "503 means no healthy backend" is now something you caused and fixed.

---

## Exercise 7: Add path-based routing

**Goal:** Prove L7 routing by URL (Q2).

**Steps:** Add a second backend pool and an ACL to the frontend, restart HAProxy, and request both paths.

```haproxy
frontend web
    bind *:8080
    acl is_api path_beg /api
    use_backend api_pool if is_api
    default_backend api_pool
```

**What you should see:** `/api` requests follow the ACL rule; everything else uses the default backend. Check the stats page counters per backend.

**Why it matters:** Path routing is the concrete thing L4 cannot do.

---

## Exercise 8: Cap connections and watch the queue

**Goal:** See queueing instead of collapse (Q10).

**Steps:** Add `maxconn 2` to each server line, restart HAProxy, fire twenty parallel requests, and watch the queue column in stats while they run.

```bash
for i in $(seq 20); do curl -s localhost:8080 & done; wait
```

**What you should see:** Requests still succeed but queue at HAProxy; queue length rises, then drains.

**Why it matters:** Queue time is your capacity signal — you have seen it move.

---

## Exercise 9: Read the timing fields in the log

**Goal:** Prove where time went, from one log line (Q11).

**Steps:** Follow HAProxy's logs, send a few requests, and identify the queue/connect/response timing fields.

```bash
docker logs haproxy 2>&1 | tail -5
```

**What you should see:** Each line carries the backend name, status code and timing breakdown.

**Why it matters:** In an incident, that split ends the "is it the balancer?" argument.

---

## Cleanup

```bash
docker rm -f haproxy api1 api2
docker network rm lb-lab
```
