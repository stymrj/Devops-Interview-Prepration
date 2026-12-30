# IPv6 Dual-Stack Networking in Production Interview Preparation Guide

*How to Answer IPv6 and Dual-Stack Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. Why IPv6 and what dual-stack really means
2. Addressing, routing and neighbour discovery
3. Running dual-stack in production
4. Debugging the failures interviews love

---

## Why IPv6 and what dual-stack really means

### Q1: Why do we need IPv6 if NAT works fine?

**How to Answer:**

"NAT stretched IPv4, but it also broke end-to-end connectivity and added state everywhere — port exhaustion, hairpinning, and painful peer-to-peer traffic. IPv6 gives us a huge address space, so every workload can have a globally routable address without translation. That simplifies load balancing, logging, and security policy because the address I see is the real source. NAT was a workaround, not a design I want to keep scaling."

**Key Point:** "IPv6 removes the need for NAT; it doesn't just add more addresses."

---

### Q2: What does dual-stack actually mean in production?

**How to Answer:**

"It means a host or service runs IPv4 and IPv6 side by side, with both addresses, both routes, and DNS returning A and AAAA records. Clients pick whichever family works, usually preferring IPv6 through Happy Eyeballs. I treat it as two parallel networks that both need monitoring, firewall rules, and testing. The classic failure is shipping AAAA records before the IPv6 path is actually ready."

```bash
dig +short A api.example.com
dig +short AAAA api.example.com
```

**Key Point:** "Dual-stack is two networks to operate, not one network with a bonus address."

---

### Q3: How is an IPv6 address structured?

**How to Answer:**

"It's 128 bits written as eight groups of hex, and I read it as a prefix plus an interface identifier. A typical allocation is a /64 subnet, which leaves 64 bits for hosts — that fixed boundary is what SLAAC expects. Leading zeros can be dropped and one run of zeros becomes a double colon. When I see fe80::, that's link-local, and 2000::/3 is global unicast."

```bash
ip -6 addr show scope global
```

**Key Point:** "A /64 per subnet is the convention everything else assumes."

---

## Addressing, routing and neighbour discovery

### Q4: SLAAC vs DHCPv6 — which one do you use?

**How to Answer:**

"With SLAAC, the router advertises the prefix and the host builds its own address, often with privacy extensions rotating it. DHCPv6 gives me central assignment and options, but Android famously doesn't support it, so I can't rely on it everywhere. In cloud and Kubernetes I usually assign addresses explicitly or through the platform, not SLAAC. The interview trap is assuming DHCPv6 works like DHCPv4 — it doesn't carry a default gateway; that still comes from router advertisements."

**Key Point:** "The gateway comes from router advertisements, never from DHCPv6."

---

### Q5: What replaced ARP in IPv6?

**How to Answer:**

"Neighbour Discovery Protocol, built on ICMPv6. Instead of broadcast ARP, a host multicasts a neighbour solicitation to a solicited-node multicast address derived from the target. That scales better and avoids broadcast storms. If neighbour discovery breaks — usually because someone blocked ICMPv6 — addresses exist but nothing resolves, and it looks like a mysterious total outage."

```bash
ip -6 neigh show
ping6 -c3 fe80::1%eth0
```

**Key Point:** "Block ICMPv6 and you break IPv6 itself, not just ping."

---

### Q6: Why is blocking all ICMPv6 a production bug?

**How to Answer:**

"Because ICMPv6 carries neighbour discovery, router advertisements, and Packet Too Big messages for path MTU discovery. In IPv4 I could often get away with dropping ICMP; in IPv6 that breaks address resolution and creates MTU black holes where small requests work and large responses hang. I allow the essential types — especially Packet Too Big — and rate-limit the rest. This is one of the most common self-inflicted dual-stack outages."

**Key Point:** "ICMPv6 is part of the protocol, not an optional diagnostic."

---

### Q7: What is path MTU discovery and why does it fail?

**How to Answer:**

"IPv6 routers never fragment packets in transit, so the sender must learn the smallest MTU on the path. When a packet is too big, a router returns an ICMPv6 Packet Too Big message and the sender shrinks its packets. If a firewall drops that message, connections hang on large transfers while pings succeed — the classic MTU black hole. My fixes are allowing Packet Too Big, or clamping MSS at the edge as a safety net."

**Key Point:** "No router fragmentation in IPv6 means PMTUD messages must get through."

---

## Running dual-stack in production

### Q8: How do you roll out dual-stack safely?

**How to Answer:**

"I start inside-out: enable IPv6 on the network and hosts, verify routing and firewall parity, then test services on AAAA in a staging DNS name. Only after synthetic checks pass over IPv6 do I publish AAAA records for production, with a low TTL so I can pull them back fast. I monitor success rate split by address family, because aggregate dashboards hide a broken v6 path. Publishing AAAA is the commitment point — everything before that is rehearsal."

**Key Point:** "Publish AAAA last, with a low TTL and per-family monitoring ready."

---

### Q9: What changes for firewalls and security groups?

**How to Answer:**

"Every rule needs a v6 twin, and the dangerous gap is an IPv4 rule I hardened while the IPv6 side stayed open. Security groups and NACLs in cloud treat the families separately, so I audit both. I also drop the NAT-as-security mindset: with global addresses, the firewall is the boundary, not address translation. Egress rules matter just as much, because a host with a global v6 address can reach out directly."

**Key Point:** "Dual-stack doubles the policy surface — audit both families."

---

### Q10: How does dual-stack affect Kubernetes?

**How to Answer:**

"A dual-stack cluster gives pods and services both families, but the CNI, kube-proxy or its replacement, and the cloud load balancer all have to support it. Service IP family policy decides whether a service is single-stack or dual-stack, and the first family in the list is the primary. The traps are nodes without v6 routes, egress to v4-only dependencies, and tools that assume an IP fits in 32 bits. I check `ipFamilyPolicy` before blaming the app."

```yaml
spec:
  ipFamilyPolicy: PreferDualStack
  ipFamilies: [IPv6, IPv4]
```

**Key Point:** "In Kubernetes, dual-stack is a CNI and policy decision, not just a flag."

---

### Q11: NAT64 and DNS64 — when do you need them?

**How to Answer:**

"When I run IPv6-only workloads that still need to reach IPv4-only services. DNS64 synthesises AAAA records from A records, and NAT64 translates the traffic to the real IPv4 destination. It works well for outbound client traffic, but literal IPv4 addresses in configs and protocols that embed IPs break. I see it as a bridge during migration, not the destination."

**Key Point:** "NAT64/DNS64 lets v6-only clients reach v4-only services."

---

## Debugging the failures interviews love

### Q12: Users say the site is slow after enabling IPv6. What do you check?

**How to Answer:**

"Usually the IPv6 path is broken and clients wait for Happy Eyeballs fallback to IPv4, which adds seconds. I test both families separately with curl -4 and curl -6 and compare timings. Then I check whether AAAA is published for a service whose v6 listener, route, or firewall rule is missing. Slow-after-IPv6 almost always means broken v6 plus fallback delay, not slow v6 itself."

```bash
curl -4 -o /dev/null -w '%{time_total}\n' https://api.example.com
curl -6 -o /dev/null -w '%{time_total}\n' https://api.example.com
```

**Key Point:** "Compare families separately; fallback delay is the usual culprit."

---

### Q13: How do you debug a host that has an IPv6 address but no connectivity?

**How to Answer:**

"I walk the layers: is the address global or only link-local, is there a default route via a router advertisement, and does neighbour discovery resolve the gateway? Then I ping the gateway, then an external v6 address, then test DNS and MTU with a large packet. Most cases turn out to be a missing default route, blocked ICMPv6, or a /128 host route with no on-link prefix. The address existing proves almost nothing — routing and ND do the real work."

```bash
ip -6 route show default
ip -6 neigh show
tracepath6 -n 2606:4700:4700::1111
```

**Key Point:** "Address, route, neighbour, MTU — check in that order."
