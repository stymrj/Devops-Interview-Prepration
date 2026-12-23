# Certificate & PKI Automation in Production Interview Preparation Guide

*How to Answer Certificate & PKI Automation Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. Why certificates cause outages
2. How trust and chains work
3. ACME and cert-manager in practice
4. Rotation, expiry monitoring and incident response

---

## Why certificates cause outages

### Q1: Why do expired certificates still take down big companies?

**How to Answer:**

"Because a certificate is a hard deadline hiding inside a system that otherwise looks healthy. The app, the load balancer and DNS can all be fine, but the moment the cert expires, every client refuses the connection. The usual root cause is not cryptography, it's ownership — nobody knew which team owned that cert, or renewal was a manual calendar reminder. So I treat certificates like any other production dependency: inventoried, automated and alerted on well before expiry."

**Key Point:** "Expiry outages are an ownership and automation problem, not a crypto problem."

---

### Q2: What is PKI, in plain words?

**How to Answer:**

"PKI is the system that lets a client trust that a server really is who it claims to be. A certificate authority signs a certificate that binds a public key to a name, like `api.example.com`. My browser or service already trusts a set of root CAs, so it can verify that signature chain without asking me. The private key stays on the server and proves identity during the TLS handshake, which is why protecting it matters as much as the certificate itself."

**Key Point:** "A CA vouches for a name and a public key; the private key proves you own it."

---

### Q3: What is the difference between a root, intermediate and leaf certificate?

**How to Answer:**

"The leaf is my server's own certificate, the one with my hostname on it. An intermediate CA signs the leaf, and a root CA signs the intermediate. Roots are kept offline and are pre-installed in trust stores, so day-to-day signing happens through intermediates that can be revoked or replaced if something goes wrong. When I deploy, I serve the leaf plus the intermediates as a chain, because the client usually only has the root."

```bash
openssl s_client -connect api.example.com:443 -servername api.example.com -showcerts </dev/null
```

**Key Point:** "Leaf is mine, intermediates link it up, the root is what clients already trust."

---

### Q4: What breaks when the chain is incomplete?

**How to Answer:**

"Some clients still connect because they cache intermediates or fetch them, so it can look fine in my browser. Stricter clients, especially mobile apps and backend services, fail with an 'unable to verify the first certificate' style error. That's why I always test with `openssl s_client` and check the verify return code, not just a browser. Serving the full chain from the load balancer or ingress removes the guesswork entirely."

```bash
echo | openssl s_client -connect api.example.com:443 -servername api.example.com 2>/dev/null | grep -E "Verify return code|issuer|subject"
```

**Key Point:** "A missing intermediate passes in browsers and fails in strict clients — always serve the full chain."

---

## How trust and chains work

### Q5: How do you inspect a certificate quickly during an incident?

**How to Answer:**

"I check four things first: who it's issued to, who issued it, the expiry dates, and whether the name I connected to is in the SAN list. `openssl x509` shows me a local file, and `s_client` shows me what the server is actually presenting, which is not always the same thing. That distinction catches the classic case where someone renewed the cert on disk but never reloaded the service. I also confirm the private key matches the certificate before blaming the CA."

```bash
openssl x509 -in cert.pem -noout -subject -issuer -dates -ext subjectAltName
openssl x509 -noout -modulus -in cert.pem | openssl md5
openssl rsa  -noout -modulus -in key.pem  | openssl md5   # must match
```

**Key Point:** "Check what's presented, not what's on disk — SANs, dates, issuer, and key match."

---

### Q6: Why do SANs matter more than the common name now?

**How to Answer:**

"Modern clients ignore the old common name field and match the hostname against the Subject Alternative Name list. So a cert for `example.com` will not automatically cover `api.example.com` unless that name, or a wildcard, is in the SANs. A wildcard like `*.example.com` covers one level only, so it matches `api.example.com` but not `v1.api.example.com`. When I debug a name mismatch, the SAN list is the first thing I print."

**Key Point:** "Clients match SANs, not CN — and a wildcard covers exactly one label."

---

### Q7: Public CA or private CA — how do you choose?

**How to Answer:**

"Anything a browser or a customer touches gets a public CA certificate, because their devices already trust it. Internal service-to-service traffic is where a private CA makes sense, since I control the trust store on both ends and I can issue short-lived certs freely. The trade-off is that with a private CA, I own the whole lifecycle: issuing, distributing the root, rotating it and revoking. If I can't operate that properly, a public CA with automation is the safer default."

**Key Point:** "Public CA for customers, private CA only where I control both trust stores."

---

### Q8: What is mTLS, and where does certificate automation fit in?

**How to Answer:**

"In normal TLS only the server proves its identity; in mTLS the client presents a certificate too, so both sides authenticate each other. That is strong, but it multiplies the number of certificates from a handful of servers to every workload. Nobody can rotate thousands of workload certs by hand, so mTLS only works with automated issuance, like a service mesh or SPIFFE/SPIRE handing out short-lived identities. Short lifetimes also reduce how much I depend on revocation, which is historically the weakest part of PKI."

**Key Point:** "mTLS at scale is an automation problem first and a security feature second."

---

## ACME and cert-manager in practice

### Q9: How does ACME / Let's Encrypt issuance actually work?

**How to Answer:**

"ACME is a protocol that lets my server prove it controls a domain and get a certificate without a human in the loop. In an HTTP-01 challenge, the CA fetches a token from a well-known URL on my domain; in DNS-01, I publish a TXT record instead. DNS-01 is the one I need for wildcard certs and for services that aren't publicly reachable. Once the challenge passes, the CA issues a short-lived cert, typically 90 days, and my client renews it automatically well before expiry."

```bash
certbot certonly --dns-route53 -d example.com -d '*.example.com'
```

**Key Point:** "ACME proves domain control automatically — HTTP-01 for hosts, DNS-01 for wildcards and private services."

---

### Q10: How does cert-manager work on Kubernetes?

**How to Answer:**

"cert-manager watches Certificate and Ingress resources, talks to an issuer like Let's Encrypt or an internal CA, and writes the resulting cert and key into a Kubernetes Secret. My ingress controller or app mounts that Secret, and cert-manager renews it before expiry and updates the Secret in place. The pieces I debug are the Certificate, the CertificateRequest, the Order and the Challenge objects, in that order. Most failures I see are DNS or ingress routing problems stopping the challenge, not cert-manager itself."

```yaml
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: api-tls
spec:
  secretName: api-tls
  dnsNames: [api.example.com]
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
```

**Key Point:** "cert-manager turns a Certificate object into a renewed Secret — debug Certificate → Request → Order → Challenge."

---

### Q11: How do you handle certificates on AWS without managing servers?

**How to Answer:**

"For anything behind an ALB, CloudFront or API Gateway, I use AWS Certificate Manager, because ACM issues, renews and deploys the cert for me and I never touch the private key. The catch is that ACM public certs can't be exported, so they only work with AWS services that integrate with ACM. For EC2, containers or anything outside AWS, I fall back to ACME automation or a private CA with an agent doing rotation. Choosing based on where TLS terminates saves me from building automation AWS already gives me free."

**Key Point:** "If TLS terminates on an AWS service, let ACM own renewal; automate with ACME everywhere else."

---

### Q12: How short should certificate lifetimes be?

**How to Answer:**

"Shorter is safer, because a leaked key or a mis-issued cert is useful for less time and revocation matters less. Public certs are capped at about a year and Let's Encrypt issues 90 days, which forces automation — and that forcing function is the point. For internal workloads I like hours to days, issued automatically, because then rotation is a non-event. The rule I follow is simple: if a human has to remember to renew it, the lifetime is already too long for the process I have."

**Key Point:** "Short lifetimes force automation, and automation is what actually prevents expiry outages."

---

## Rotation, expiry monitoring and incident response

### Q13: How do you monitor certificates so expiry never surprises you?

**How to Answer:**

"I monitor from the outside, the way a client sees it, because that catches a stale cert being served after a failed reload. A blackbox exporter probing the TLS endpoint gives me days-to-expiry per hostname, and I alert at 30, 14 and 3 days with increasing urgency. I also keep an inventory — every hostname, owner, issuer and expiry — because you can't alert on a cert you don't know exists. The alert needs an owner and a runbook link, otherwise it's just noise someone acknowledges and forgets."

```yaml
# Prometheus alert sketch
- alert: CertificateExpiringSoon
  expr: (probe_ssl_earliest_cert_expiry - time()) / 86400 < 14
  labels: { severity: warning }
  annotations:
    summary: "TLS cert for {{ $labels.instance }} expires in <14 days"
```

**Key Point:** "Probe expiry from outside, alert in tiers, and give every cert an owner."

---

### Q14: A certificate expires at 3 AM and the site is down. Walk me through your response.

**How to Answer:**

"First I confirm it really is expiry and not DNS or the load balancer, by checking what cert is being presented and its dates. Then I get a valid cert issued the fastest safe way — usually re-running the ACME client or cert-manager and fixing whatever challenge failed, rather than hand-building files. After deploying, I verify from outside with `s_client` and a real request, because 'renewed on disk' is not 'fixed'. Finally I write the postmortem around why monitoring and automation both missed it, since one failure is an accident and two is a system problem."

```bash
echo | openssl s_client -connect api.example.com:443 -servername api.example.com 2>/dev/null | openssl x509 -noout -dates
kubectl describe certificate api-tls   # if cert-manager owns it
```

**Key Point:** "Confirm, re-issue through the automation, verify from outside, then fix why both safeguards missed it."

---

### Q15: What are the common ways certificate automation silently fails?

**How to Answer:**

"The classics are a DNS record the challenge can't create, a rate limit at the CA, a clock-skewed server, and a renewed Secret that the app never reloads. I've also seen staging CA certs reach production, which browsers reject, and wildcards requested over HTTP-01, which can't work. My defence is to test renewal in staging against the real issuer, alert on failed orders as well as near-expiry, and make the app reload or restart cleanly when the Secret changes. Automation I never watch is just a slower manual process."

**Key Point:** "Watch failed renewals, not just expiry dates — and make sure the app actually reloads the new cert."

---
