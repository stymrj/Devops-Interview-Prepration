# BGP, Anycast & Internet Routing in Production Interview Preparation Guide

*How to Answer BGP and Anycast Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. How the internet actually routes
2. Anycast in production
3. Operating and debugging routing

---

## How the internet actually routes

### Q1: What is BGP, and why should a DevOps engineer care about it?

**How to Answer:**

"BGP is the routing protocol autonomous systems use to tell each other which IP prefixes they can reach. My cloud VPC routing stops at the edge — beyond that, BGP decides whether users in another country can reach me at all. I may never configure a router myself, but when traffic vanishes for one ISP or one region, BGP is usually where the story is. Knowing the basics stops me blaming my load balancer for an internet-level problem."

**Key Point:** "BGP is how networks announce reachability to each other across the internet."

---

### Q2: What is an autonomous system and a prefix?

**How to Answer:**

"An autonomous system, or AS, is a network under one administration — an ISP, a cloud provider, or a large company — identified by an AS number. A prefix is a block of IP addresses, like a /24, that the AS announces as reachable through it. Routers build paths of AS numbers, so a route looks like a chain of networks handing traffic along. When I debug reachability, I think in prefixes and AS paths, not individual IPs."

**Key Point:** "AS = one network with a number; prefix = the address block it announces."

---

### Q3: How does BGP pick one path over another?

**How to Answer:**

"BGP is policy-driven, not shortest-path like IGPs inside a data centre. Each network applies its own preferences — local preference, AS-path length, and other attributes — so the 'best' path is whatever each operator's policy says. That also means the return path can be completely different from the forward path. I never assume symmetry when I am debugging latency or packet loss across the internet."

```text
show ip bgp 203.0.113.0/24   # paths, AS path, local-pref per neighbour
```

**Key Point:** "BGP path selection is policy first, distance second — and paths are often asymmetric."

---

### Q4: eBGP vs iBGP — what is the difference?

**How to Answer:**

"eBGP runs between different autonomous systems, like my company peering with an ISP. iBGP runs inside one AS, spreading externally learned routes between my own routers. The trap is that iBGP does not modify the AS path, so it needs route reflectors or a full mesh to avoid loops and missing routes. In cloud work I mostly meet eBGP, for example with Direct Connect or ExpressRoute to an on-premises network."

**Key Point:** "eBGP talks to other networks; iBGP spreads those routes inside mine."

---

## Anycast in production

### Q5: What is anycast, in one breath?

**How to Answer:**

"Anycast means the same IP address is announced from many locations at once, and BGP sends each user to whichever location routing thinks is closest. It is how public DNS resolvers and CDNs put one address in front of a global fleet. There is no DNS trickery — the routing layer itself does the steering. If one site withdraws its announcement, traffic naturally shifts to the next site."

**Key Point:** "One IP, many locations, BGP picks the nearest — that is anycast."

---

### Q6: Anycast vs unicast vs DNS-based load balancing?

**How to Answer:**

"Unicast is one IP in one place, so a failure there is a hard failure. DNS load balancing steers by returning different IPs, but it is slowed by resolver caching and TTLs. Anycast steers at the routing layer, so failover is as fast as BGP convergence and clients need no changes. The trade-off is control: with DNS I choose per query, with anycast I only influence routing policy."

**Key Point:** "DNS steers slowly with cache lag; anycast steers at routing speed."

---

### Q7: Why is anycast great for UDP but trickier for TCP?

**How to Answer:**

"UDP requests like DNS are usually one packet out, one packet back, so it does not matter if the next query lands on a different site. TCP is a long-lived connection pinned to one server's state, so if routing shifts mid-connection, packets arrive at a site that never saw the handshake and get reset. In practice anycast TCP works because routes are fairly stable, but I keep connections short or terminate at an edge that can absorb shifts. Long-lived TCP over anycast needs real care."

**Key Point:** "Stateless UDP loves anycast; stateful TCP breaks if routing moves mid-flow."

---

### Q8: How does anycast help against DDoS attacks?

**How to Answer:**

"Attack traffic to an anycast address spreads across every site announcing it, instead of crushing one location. Each site only absorbs the share routed to it, and I can withdraw a saturated site so its traffic redistributes. It does not filter anything by itself, but it buys headroom and keeps clean regions clean. That is a big reason DNS and CDN providers are built on anycast."

**Key Point:** "Anycast dilutes an attack across all sites instead of one."

---

## Operating and debugging routing

### Q9: What is a BGP route leak or hijack?

**How to Answer:**

"A hijack is when a network announces a prefix it does not own, and traffic for that prefix flows to the wrong place. A leak is when routes get re-announced beyond where they were meant to go, often through a misconfigured customer. Both happen in the real world and can blackhole or intercept traffic for minutes to hours. My defence is monitoring my prefixes from outside and filtering what I accept and announce."

**Key Point:** "Hijack = announcing someone else's prefix; leak = re-announcing beyond intent."

---

### Q10: What do RPKI and route filtering do?

**How to Answer:**

"RPKI lets a prefix owner cryptographically state which AS may announce it, and routers can drop announcements that fail that check. Filtering is the manual version: I only accept prefixes a neighbour is expected to send, and only announce my own. Together they stop most accidental hijacks before they propagate. If I run BGP at all, I treat RPKI validation and strict filters as non-negotiable."

```bash
# Check how the world sees a prefix and its RPKI status
curl -s "https://stat.ripe.net/data/rpki-validation/data.json?resource=AS64500&prefix=203.0.113.0/24"
```

**Key Point:** "RPKI proves who may announce a prefix; filtering enforces it locally."

---

### Q11: Users in one region cannot reach us, but everything looks healthy. Where do you look?

**How to Answer:**

"I first check from outside my own network, because my dashboards only prove the app is up, not that it is reachable. I use looking glasses and traceroutes from the affected region to see where packets stop and which AS path they take. If one ISP's path dies at a particular hop, it is a routing or peering problem, not my servers. Then I open a case with the provider with those traces attached instead of guessing."

```bash
mtr --report-wide example.com        # path + loss per hop
traceroute -n example.com            # where forwarding stops
```

**Key Point:** "Healthy app plus unreachable region usually means routing — prove it from outside."

---

### Q12: When would you run BGP yourself instead of letting the cloud handle it?

**How to Answer:**

"I run BGP when I own address space and need control — anycast across providers, multi-cloud failover, or hybrid connectivity where routes must fail over automatically. With Direct Connect or a VPN, BGP is also how my on-premises and cloud networks exchange routes dynamically instead of static entries. If I am single-cloud with provider IPs, I happily let the provider own this layer. The moment reachability becomes my product, BGP becomes my job."

**Key Point:** "Own the prefixes and the failover needs, and BGP becomes yours to run."

---
