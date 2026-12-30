# IPv6 Dual-Stack Networking in Production — Cheat Sheet

## Address quick reference

| Prefix | Meaning |
|---|---|
| `::1/128` | Loopback |
| `fe80::/10` | Link-local (every interface, needs `%iface` to use) |
| `2000::/3` | Global unicast |
| `fc00::/7` | Unique local (private, like RFC1918) |
| `ff00::/8` | Multicast |
| `64:ff9b::/96` | NAT64 well-known prefix |

## Rules that decide interviews

- **/64 per subnet** — SLAAC assumes it; smaller subnets break autoconfiguration.
- **Gateway comes from router advertisements**, never from DHCPv6.
- **ICMPv6 is mandatory** — neighbour discovery, RA, and Packet Too Big ride on it.
- **No router fragmentation** — senders rely on path MTU discovery.
- **Dual-stack = two networks** — routes, firewall rules, monitoring for both families.
- **Publish AAAA last**, low TTL, per-family success metrics ready.

## Commands

```bash
ip -6 addr show scope global     # global addresses
ip -6 route show default         # default route + gateway
ip -6 neigh show                 # neighbour cache (replaces ARP table)
dig +short AAAA api.example.com  # what clients will try first
curl -6 -v https://api.example.com   # force IPv6
curl -4 -v https://api.example.com   # force IPv4 for comparison
tracepath6 -n <addr>             # path MTU per hop
ping6 -M do -s 1400 <addr>       # probe MTU black holes
ss -6 -tlnp                      # IPv6 listeners
```

## Failure patterns

| Symptom | Likely cause |
|---|---|
| Slow after enabling IPv6 | Broken v6 path, Happy Eyeballs fallback delay |
| Small requests OK, large hang | MTU black hole — Packet Too Big blocked |
| Address exists, nothing resolves | ICMPv6 blocked, neighbour discovery dead |
| Works on v4, refused on v6 | Service not listening on `::` or firewall gap |
| Host has only `fe80::` | No RA / no prefix advertised on that segment |
| v6-only pod can't reach a dependency | Needs NAT64/DNS64 or a dual-stack egress |

## Rollout checklist

1. IPv6 on network + hosts, routes verified.
2. Firewall/security-group parity audited for both families.
3. Services listening on `::` (check whether that also covers v4).
4. Synthetic checks per family green in staging.
5. Publish AAAA with low TTL; watch per-family error rate.
6. Rollback = remove AAAA; keep the v6 network for debugging.
