# HAProxy & Load Balancing in Production Interview Preparation Guide

*How to Answer HAProxy and Load Balancing Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. [Load Balancing Basics](#load-balancing-basics)
2. [HAProxy in Production](#haproxy-in-production)
3. [Failure, Scale and Debugging](#failure-scale-and-debugging)

---

## Load Balancing Basics

### Q1: What does a load balancer actually do, beyond spreading traffic?

**How to Answer:**

"Spreading requests is the visible part, but the real job is hiding failure and change from clients. My clients connect to one stable name while I add, remove, drain and replace backends behind it. The balancer also health-checks those backends, so a dead server stops getting traffic without anyone editing DNS. When I explain it, I say the load balancer is the one place where traffic policy lives — who gets traffic, how much, and when they stop."

**Key Point:** "A load balancer hides backend churn and failure behind one stable endpoint."

---

### Q2: What's the difference between L4 and L7 load balancing?

**How to Answer:**

"L4 works on TCP connections — it sees IPs and ports, not HTTP, so it's fast and protocol-agnostic, but it can't route by path or header. L7 terminates HTTP, so I can route `/api` to one pool, add headers, do cookie-based stickiness and retry a request. The cost is more CPU and more config to get wrong. My rule: L7 when I need HTTP decisions, L4 when I just need raw, fast forwarding — databases and gRPC often stay L4."

**Key Point:** "L4 forwards connections; L7 understands requests and can route on them."

---

### Q3: Which balancing algorithm do you pick, and why?

**How to Answer:**

"Round robin is fine when requests are uniform and backends are identical. For real APIs, request cost varies a lot, so I prefer least-connections — it sends new work to the backend with the fewest in-flight requests, which naturally avoids a slow server. Weighted versions handle mixed instance sizes. I avoid source-IP hashing unless I truly need stickiness, because one big NAT can pin half my traffic to one backend."

```haproxy
backend api_pool
    balance leastconn
    server api1 10.0.1.11:8080 check weight 2
    server api2 10.0.1.12:8080 check weight 1
```

**Key Point:** "Least-connections for uneven request costs; round robin only for uniform work."

---

### Q4: When do you need sticky sessions, and what's the trap?

**How to Answer:**

"I need stickiness when session state lives in one backend's memory — old apps, some WebSocket setups. HAProxy can pin with a cookie it inserts, which survives better than source-IP hashing. The trap is that stickiness fights balancing: one backend gets hot, deploys get awkward, and if that backend dies the session dies anyway. My honest answer is stickiness is a workaround — the fix is moving session state to Redis or a token so any backend can serve anyone."

**Key Point:** "Stickiness papers over stateful backends; externalise the state instead."

---

## HAProxy in Production

### Q5: Walk me through a minimal production HAProxy config.

**How to Answer:**

"I think in three blocks: `global` for process settings like max connections, `defaults` for shared timeouts and logging, then `frontend` and `backend` pairs. The frontend binds a port and decides which backend pool gets the request. The backend lists servers with health checks. Keeping timeouts in `defaults` matters — most HAProxy incidents I've seen trace back to a timeout nobody set on purpose."

```haproxy
defaults
    mode http
    timeout connect 5s
    timeout client  30s
    timeout server  30s
    option httplog

frontend web
    bind *:443 ssl crt /etc/haproxy/certs/site.pem
    default_backend api_pool
```

**Key Point:** "Global, defaults, frontend, backend — and set every timeout deliberately."

---

### Q6: How do health checks work, and how do you tune them?

**How to Answer:**

"HAProxy probes each backend on an interval and only routes to ones passing. A plain TCP check just proves the port is open, so I use an HTTP check against a real health endpoint that verifies the app can actually serve — but not so deep that a slow database marks every backend down at once. I tune `inter`, `fall` and `rise` so one blip doesn't flap a server out, but a real failure leaves rotation in seconds. Flapping is worse than a slightly slow detection."

```haproxy
backend api_pool
    option httpchk GET /healthz
    http-check expect status 200
    server api1 10.0.1.11:8080 check inter 2s fall 3 rise 2
```

**Key Point:** "Check the app, not just the port — and tune against flapping."

---

### Q7: How do you deploy or remove a backend without dropping requests?

**How to Answer:**

"I put the server into drain mode first — HAProxy stops sending it new connections but lets existing ones finish. Then I wait for its connection count to reach zero before stopping the process. For deploys, I drain, upgrade, health-check, then bring it back, one backend at a time. The mistake is killing the process and hoping retries cover it; draining is boring and that's exactly why it works."

```bash
# via the HAProxy runtime socket
echo "set server api_pool/api1 state drain" | socat stdio /run/haproxy/admin.sock
echo "show stat" | socat stdio /run/haproxy/admin.sock | grep api1
```

**Key Point:** "Drain first, wait for zero connections, then stop — never kill and hope."

---

### Q8: Where do you terminate TLS, and what do you watch out for?

**How to Answer:**

"Usually at HAProxy, so backends speak plain HTTP on the private network and certificates live in one place. That also lets me inspect headers and route on them. The watch-outs are certificate renewal actually reloading HAProxy, keeping the private key permissions tight, and passing the original client IP and scheme through with `X-Forwarded-For` and `X-Forwarded-Proto`, or my app logs and redirects go wrong. If compliance needs encryption end to end, I re-encrypt to the backend and accept the CPU cost."

**Key Point:** "Terminate at the edge for simplicity; forward the original IP and scheme."

---

### Q9: How do you make HAProxy itself highly available?

**How to Answer:**

"One HAProxy box is a single point of failure, so I run a pair with keepalived holding a virtual IP via VRRP. Clients point at the VIP; if the active node dies, the standby takes the VIP in seconds. I also health-check HAProxy itself, not just the machine, so a hung process triggers failover too. On cloud, the managed load balancer does this for me — the VIP pattern is for VMs and bare metal where there's no managed option."

**Key Point:** "Two nodes, one virtual IP, failover on process health — not just machine health."

---

## Failure, Scale and Debugging

### Q10: A backend is slow but not down. What happens, and what do you do?

**How to Answer:**

"That's the nastiest case — health checks pass, so it keeps getting traffic, and requests pile up behind it. Least-connections helps because its in-flight count stays high, so new work goes elsewhere. I also set a server timeout and a max connection cap per backend so one sick server can't absorb everything. Then I look at queue time in the stats — if requests are queueing at HAProxy, the problem is backend capacity, not the balancer."

**Key Point:** "Slow-but-up is worse than down; cap connections and watch queue time."

---

### Q11: Which HAProxy metrics and logs do you actually look at?

**How to Answer:**

"From the stats page or Prometheus exporter: current sessions, queue length, response time, error rates split by 4xx and 5xx, and backend health transitions. In the logs, the timing fields tell me where time went — queue wait versus connect versus response — so I can prove whether HAProxy or the backend is slow. That split ends most arguments in an incident. I alert on queue growth and health flapping, not just raw error counts."

**Key Point:** "Queue time versus response time tells you whose problem it is."

---

### Q12: HAProxy versus Nginx versus a cloud load balancer — how do you choose?

**How to Answer:**

"If I'm on AWS and the shape fits, the ALB or NLB wins on zero operations — someone else patches it and it scales itself. HAProxy earns its place when I need fine control: custom health checks, runtime draining, detailed stats, or I'm on VMs where there's no managed balancer. Nginx is great when I also need caching or static serving in the same box. I don't pick on benchmarks; I pick on who operates it at 3 a.m."

**Key Point:** "Managed first if it fits; HAProxy when I need control the cloud option won't give."

---

### Q13: Walk me through debugging "users get 502s from HAProxy."

**How to Answer:**

"First I check whether it's all backends or one — the stats page shows that in seconds. A 502 usually means HAProxy connected and the backend closed or sent garbage, while 503 means no healthy backend at all, and that distinction points me in different directions. Then I read the log line's termination state and timing fields, and curl the backend directly to bypass HAProxy. Half the time it's the app crashing under load or a keep-alive mismatch; the logs tell me which before I touch config."

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://10.0.1.11:8080/healthz
grep -E ' 502 | 503 ' /var/log/haproxy.log | tail -20
```

**Key Point:** "502 is a bad backend response, 503 is no healthy backend — start from that split."
