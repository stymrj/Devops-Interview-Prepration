# BGP, Anycast & Internet Routing in Production — Hands-On Lab

Work through these on a laptop or Linux VM. Each exercise should take 5–10 minutes. Everything here is read-only observation of the public internet — no router access needed.

## Exercise 1: Trace your path to a well-known site

See the hops between you and a major anycast service.

```bash
traceroute -n one.one.one.one
mtr --report-wide one.one.one.one
```

**Check:** You can point at where your ISP hands traffic to another network.

## Exercise 2: Find which AS owns an IP

Look up the autonomous system behind an address you use daily.

```bash
whois 1.1.1.1 | grep -iE "origin|orgname|netname"
curl -s "https://stat.ripe.net/data/network-info/data.json?resource=1.1.1.1" | head -c 600
```

**Check:** You can name the AS number and the prefix containing that IP.

## Exercise 3: See anycast answer from different places

Query a resolver that tells you which site served you.

```bash
dig @1.1.1.1 CH TXT id.server +short
dig @8.8.8.8 CH TXT o-o.myaddr.l.google.com +short
```

**Check:** You can explain why the same destination IP is not one physical server.

## Exercise 4: Inspect a prefix's AS paths

Use RIPEstat to see how the world reaches a prefix.

```bash
curl -s "https://stat.ripe.net/data/bgp-state/data.json?resource=1.1.0.0/24" | head -c 1000
```

**Check:** You can read one AS path aloud and say which AS originates the prefix.

## Exercise 5: Check RPKI validation for a prefix

Confirm whether an announcement is cryptographically authorised.

```bash
curl -s "https://stat.ripe.net/data/rpki-validation/data.json?resource=AS13335&prefix=1.1.1.0/24"
```

**Check:** You can say what `valid`, `invalid`, and `unknown` each mean for a router.

## Exercise 6: Compare forward paths to two regions

Trace to a unicast host and an anycast address and compare hop counts.

```bash
traceroute -n 8.8.8.8
traceroute -n example.com
```

**Check:** You can explain why the anycast path is usually shorter.

## Exercise 7: Watch a looking glass

Open a public looking glass (for example `https://lg.he.net`) and query a route for a prefix you care about from two different cities.

**Check:** You can spot that the AS path differs by vantage point — routing is local policy.

## Exercise 8: Simulate a withdrawal on paper

Pick an anycast service and write down, step by step, what happens when one site stops announcing: who notices, what converges, what users see.

**Check:** Your notes mention BGP update propagation and why TCP sessions to that site reset.

## Exercise 9: Draft an incident checklist

Write the five commands and two external tools you would use if users in one country reported your site unreachable while your dashboards stayed green.

**Check:** The list starts with outside-in checks, not server logs.
