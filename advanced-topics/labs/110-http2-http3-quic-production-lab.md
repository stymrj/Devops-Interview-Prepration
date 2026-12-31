# HTTP/2, HTTP/3 & QUIC in Production — Hands-On Lab

Work through these on a Linux VM or laptop. Each exercise should take 5–10 minutes. Some need a curl built with HTTP/3 support; where yours lacks it, note that down — it is itself a production finding.

## Exercise 1: Which protocol did you actually get?

Request the same site three ways and record the negotiated version each time.

```bash
curl -s -o /dev/null -w '%{http_version}\n' --http1.1 https://cloudflare.com
curl -s -o /dev/null -w '%{http_version}\n' --http2 https://cloudflare.com
curl -s -o /dev/null -w '%{http_version}\n' https://cloudflare.com
```

**Check:** You can explain why the third result may still be HTTP/2 on a first visit.

## Exercise 2: Find the Alt-Svc advertisement

Look for how the server tells clients HTTP/3 exists.

```bash
curl -sI https://cloudflare.com | grep -i -E 'alt-svc|server'
```

**Check:** You can read the `h3` entry and say which UDP port it points to.

## Exercise 3: Check the DNS HTTPS record

See whether the domain advertises HTTP/3 before any connection is made.

```bash
dig +short HTTPS cloudflare.com
dig +short HTTPS google.com
```

**Check:** You can point at the `alpn` value and explain what `h3` in it means.

## Exercise 4: Force HTTP/3, then force failure

If your curl supports it, require HTTP/3; then block UDP locally or use a network that does, and watch the fallback.

```bash
curl -V | grep -i -E 'http3|quic'
curl -sI --http3-only https://cloudflare.com | head -1
```

**Check:** You can describe what a user on a UDP-blocking corporate network experiences (a silent HTTP/2 fallback, not an error).

## Exercise 5: Compare timings honestly

Time ten requests per protocol and compare medians, not single runs.

```bash
for v in --http1.1 --http2; do
  for i in $(seq 10); do
    curl -s -o /dev/null -w "$v %{time_total}\n" $v https://cloudflare.com
  done
done
```

**Check:** You can explain why a fast local network hides most of HTTP/3's advantage.

## Exercise 6: Watch QUIC on the wire

Capture UDP 443 while loading an HTTP/3 site and observe packet sizes and the handshake.

```bash
sudo tcpdump -ni any udp port 443 -c 30
```

**Check:** You can explain why you cannot read headers from this capture, and name qlog as the tool that replaces it.

## Exercise 7: Serve HTTP/2 yourself

Enable HTTP/2 on a local nginx with a self-signed certificate and verify negotiation with ALPN.

```nginx
server {
    listen 443 ssl;
    http2 on;
    ssl_certificate     /etc/nginx/tls.crt;
    ssl_certificate_key /etc/nginx/tls.key;
    root /var/www/html;
}
```

```bash
curl -skI --http2 https://localhost | head -1
openssl s_client -connect localhost:443 -alpn h2 </dev/null 2>/dev/null | grep ALPN
```

**Check:** The response says `HTTP/2` and ALPN negotiated `h2`.

## Exercise 8: Break UDP on purpose

Add a temporary firewall rule dropping outbound UDP 443, reload an HTTP/3 site in a browser, then remove the rule.

```bash
sudo iptables -A OUTPUT -p udp --dport 443 -j DROP
# load the site, check the protocol column in dev tools
sudo iptables -D OUTPUT -p udp --dport 443 -j DROP
```

**Check:** The site still loads over HTTP/2, proving fallback works — and proving why fallback-rate metrics matter.

## Exercise 9: Write the rollout checklist

Draft the checklist you would attach to a change request enabling HTTP/3 at your edge: UDP 443 open, Alt-Svc present, protocol-split dashboards, fallback alert, CPU headroom on terminators, rollback by removing the advertisement.

**Check:** Every item is verifiable with a command or a graph, not an assumption.
