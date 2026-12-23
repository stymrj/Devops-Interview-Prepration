# Certificate & PKI Automation in Production — Cheat Sheet

## The one-liner

Certificates are hard deadlines: inventory every one, automate issuance and renewal, probe expiry from outside, and give each an owner.

## Anatomy

| Piece | What it is | Watch out |
|---|---|---|
| Leaf | Your server's cert, with your hostname in SANs | Clients match SANs, not CN |
| Intermediate | CA that signs leaves | Must be served in the chain |
| Root | Pre-trusted, kept offline | Clients already have it; you serve leaf + intermediates |
| Private key | Proves identity in the handshake | Must match the cert; protect like a password |
| Wildcard `*.example.com` | Covers one label | Not `v1.api.example.com` |

## Inspect fast

```bash
# What the server actually presents
echo | openssl s_client -connect api.example.com:443 -servername api.example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName

# Chain + verify result (want: Verify return code: 0)
echo | openssl s_client -connect api.example.com:443 -servername api.example.com -showcerts </dev/null

# Local file, and key match
openssl x509 -in cert.pem -noout -subject -issuer -dates -ext subjectAltName
openssl x509 -noout -modulus -in cert.pem | openssl md5
openssl rsa  -noout -modulus -in key.pem  | openssl md5   # must match
```

## Issuance choices

| Situation | Use | Why |
|---|---|---|
| Public site, browser/customer traffic | Public CA via ACME | Already trusted everywhere |
| Wildcard or non-public host | ACME DNS-01 | HTTP-01 can't prove wildcards/unreachable hosts |
| Kubernetes ingress | cert-manager + ClusterIssuer | Certificate → Secret, auto-renewed |
| TLS ends on ALB / CloudFront / API Gateway | AWS ACM | Renewal fully managed; cert not exportable |
| Internal service-to-service, mTLS | Private CA / SPIFFE, short-lived | You control both trust stores |
| Anything renewed by a human reminder | Fix the process | That is the outage, scheduled |

## cert-manager debug order

Certificate → CertificateRequest → Order → Challenge. Stuck Challenge ≈ DNS or ingress routing, not cert-manager. Also check: staging issuer in prod, CA rate limits, app not reloading the updated Secret.

## Lifetimes

- Public: max ~1 year; Let's Encrypt 90 days — short life forces automation.
- Internal workloads: hours to days, auto-issued; rotation becomes a non-event.
- Shorter life = less dependence on revocation, PKI's weakest part.

## Monitoring

- Probe from outside (blackbox exporter): `probe_ssl_earliest_cert_expiry`.
- Alert tiers: 30 / 14 / 3 days, rising severity, owner + runbook link on every alert.
- Alert on failed renewals/orders too, not only near-expiry.
- Inventory: hostname, owner, issuer, expiry, where TLS terminates.

## 3 AM expiry playbook

1. Confirm: `s_client` dates + SANs — is it really expiry?
2. Re-issue through the automation (fix the failed challenge), don't hand-build files.
3. Deploy, then verify from outside with `s_client` and a real request.
4. Postmortem: why did monitoring *and* automation both miss it?

## Silent automation failures

DNS record the challenge can't create · CA rate limit · clock skew · renewed Secret never reloaded · staging cert in prod · wildcard over HTTP-01 · renewed on disk, service never restarted.
