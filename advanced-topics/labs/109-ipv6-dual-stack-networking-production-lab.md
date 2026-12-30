# IPv6 Dual-Stack Networking in Production — Hands-On Lab

Work through these on a Linux VM or container host. Each exercise should take 5–10 minutes.

## Exercise 1: Inventory your addresses

List every IPv6 address on the host and classify each one: link-local, global, or loopback.

```bash
ip -6 addr show
ip -6 addr show scope global
ip -6 addr show scope link
```

**Check:** You can explain why `fe80::` addresses exist even with no IPv6 configured.

## Exercise 2: Read the routing table

Find the default IPv6 route and the gateway it points to.

```bash
ip -6 route show
ip -6 route get 2606:4700:4700::1111
```

**Check:** You can name the interface and next hop used for external v6 traffic, or explain why there is none.

## Exercise 3: Neighbour discovery in action

Ping the default gateway over IPv6, then inspect the neighbour cache.

```bash
ping6 -c3 <gateway>%<interface>
ip -6 neigh show
```

**Check:** The gateway appears in the neighbour table with a MAC address and a REACHABLE or STALE state.

## Exercise 4: Compare A and AAAA answers

Pick a dual-stack hostname and compare what DNS returns for each family.

```bash
dig +short A one.one.one.one
dig +short AAAA one.one.one.one
```

**Check:** You can explain what a client does when both answers exist.

## Exercise 5: Force each family with curl

Time the same HTTPS request over IPv4 and IPv6 separately.

```bash
curl -4 -o /dev/null -s -w 'v4 %{time_total}s\n' https://one.one.one.one
curl -6 -o /dev/null -s -w 'v6 %{time_total}s\n' https://one.one.one.one
```

**Check:** If v6 fails or is much slower, you can say which layer you would inspect first.

## Exercise 6: Find the path MTU

Trace the path to an external IPv6 address and note the MTU reported at each hop.

```bash
tracepath6 -n 2606:4700:4700::1111
ping6 -M do -s 1400 -c3 2606:4700:4700::1111
```

**Check:** You can explain what a Packet Too Big message does and what happens if a firewall drops it.

## Exercise 7: Simulate a broken AAAA rollout

Using a local hosts entry or a test DNS name, point a service name at an IPv6 address where nothing listens, then time a request to it.

```bash
time curl -6 --connect-timeout 5 https://<test-name> || true
```

**Check:** You can describe the Happy Eyeballs fallback delay a real user would feel.

## Exercise 8: Audit firewall parity

List your IPv4 and IPv6 firewall rules side by side and find one rule that exists for only one family.

```bash
sudo iptables -S
sudo ip6tables -S
```

**Check:** You can state whether the gap is intentional or a dual-stack security bug.

## Exercise 9: Check a Kubernetes service's IP family

On any cluster you have access to, inspect a service's family policy. No cluster? Read the YAML in the guide and predict the pod addresses.

```bash
kubectl get svc -o custom-columns=NAME:.metadata.name,POLICY:.spec.ipFamilyPolicy,FAMILIES:.spec.ipFamilies
```

**Check:** You can explain what `PreferDualStack` does when the cluster cannot allocate both families.
