# BGP, Anycast & Internet Routing in Production — Cheat Sheet

## Core vocabulary

| Term | Meaning |
|---|---|
| AS | Autonomous system — one network, one AS number |
| Prefix | Address block announced as reachable, e.g. `203.0.113.0/24` |
| eBGP / iBGP | BGP between ASes / inside one AS |
| Anycast | Same IP announced from many sites; BGP routes to the nearest |
| RPKI | Cryptographic proof of who may announce a prefix |

## Rules that decide interviews

- **BGP is policy, not shortest path.** Local preference and operator policy beat distance; forward and return paths often differ.
- **Anycast steers at routing speed.** DNS steering lags behind resolver caches and TTLs.
- **UDP loves anycast, TCP tolerates it.** A mid-connection route shift resets TCP; keep flows short or edge-terminated.
- **Anycast dilutes DDoS.** Attack traffic spreads across every announcing site; withdraw a saturated site to redistribute.
- **Hijack vs leak:** announcing someone else's prefix vs re-announcing routes beyond intent.
- **RPKI + filtering are mandatory** if you run BGP: validate origins, accept only expected prefixes, announce only your own.
- **Healthy app, unreachable region = routing until proven otherwise.** Check from outside first.

## Commands

```bash
traceroute -n example.com                 # where forwarding stops
mtr --report-wide example.com             # loss/latency per hop
whois 1.1.1.1                             # owning network / origin AS
dig @1.1.1.1 CH TXT id.server +short      # which anycast site answered
curl -s "https://stat.ripe.net/data/bgp-state/data.json?resource=1.1.0.0/24"
```

## Failure patterns

| Symptom | Likely cause |
|---|---|
| One ISP's users cannot reach you | Peering/route problem on that ISP's path |
| Reachable, but latency doubled overnight | Path changed — longer AS path or congested transit |
| Traffic arriving at the wrong company | Prefix hijack or leak — check RPKI and looking glasses |
| TCP resets during a site failover | Anycast shift moved flows to a site without connection state |
| Hybrid cloud routes stale after link failure | BGP session down / failover path not announcing |
