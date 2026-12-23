# Certificate & PKI Automation in Production — Hands-On Lab

Nine drills that turn certificate answers into real experience. Each exercise gives you a goal, the steps, what you should see, and why it matters in the interview.

You need a Linux machine with `openssl` and internet access for the read-only checks. Exercises 4 and 6 create throwaway local files only — never use lab keys or self-signed certs in production.

```bash
openssl version
mkdir -p ~/pki-lab && cd ~/pki-lab
```

---

## Exercise 1: Inspect a live certificate like an incident

**Goal:** Read subject, issuer, dates and SANs for a real site (Q5, Q6).

**Steps:** Pull the presented certificate and print the fields you would check at 3 AM.

```bash
echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates -ext subjectAltName
```

**You should see:** A SAN list containing the hostname and a `notAfter` date in the future.

**Why it matters:** This is the exact first command in an expiry incident.

---

## Exercise 2: Verify the full chain

**Goal:** Confirm the server presents leaf plus intermediates (Q3, Q4).

**Steps:** Show the chain and the verify result.

```bash
echo | openssl s_client -connect example.com:443 -servername example.com -showcerts 2>/dev/null \
  | grep -E "^ [0-9] s:|^   i:|Verify return code"
```

**You should see:** At least two certificates (leaf, then intermediate) and `Verify return code: 0 (ok)`.

**Why it matters:** A missing intermediate passes in browsers and fails in strict clients.

---

## Exercise 3: Days-to-expiry check you could alert on

**Goal:** Turn expiry into a number, the way monitoring does (Q13).

**Steps:** Extract `notAfter` and compute days remaining.

```bash
end=$(echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null \
  | openssl x509 -noout -enddate | cut -d= -f2)
echo "expires: $end"
echo "days left: $(( ( $(date -d "$end" +%s) - $(date +%s) ) / 86400 ))"
```

**You should see:** A positive number of days; imagine alerting at 30, 14 and 3.

**Why it matters:** Interviewers want tiered alerting, not a calendar reminder.

---

## Exercise 4: Build a tiny private CA and issue a leaf

**Goal:** Understand root → leaf signing with your own hands (Q2, Q3, Q7).

**Steps:** Create a root CA, then sign a leaf for `api.lab.local` with SANs.

```bash
openssl req -x509 -newkey rsa:2048 -nodes -days 30 \
  -keyout ca.key -out ca.crt -subj "/CN=Lab Root CA"
openssl req -newkey rsa:2048 -nodes -keyout api.key -out api.csr -subj "/CN=api.lab.local"
printf "subjectAltName=DNS:api.lab.local,DNS:localhost\n" > ext.cnf
openssl x509 -req -in api.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -days 7 -out api.crt -extfile ext.cnf
openssl verify -CAfile ca.crt api.crt
```

**You should see:** `api.crt: OK`.

**Why it matters:** A private CA is only trustworthy where you control the trust store — this shows why.

---

## Exercise 5: Prove the key matches the certificate

**Goal:** Catch the mismatched key/cert deploy before blaming the CA (Q5).

**Steps:** Compare modulus hashes, then deliberately compare against the CA key.

```bash
openssl x509 -noout -modulus -in api.crt | openssl md5
openssl rsa  -noout -modulus -in api.key | openssl md5   # matches
openssl rsa  -noout -modulus -in ca.key  | openssl md5   # does not match
```

**You should see:** The first two hashes identical, the third different.

**Why it matters:** "Renewed but won't start" is often just the wrong key file.

---

## Exercise 6: Serve TLS locally and break the SAN

**Goal:** See a name-mismatch failure the way a client sees it (Q6).

**Steps:** Serve your lab cert, connect with the right name, then the wrong one.

```bash
openssl s_server -accept 8443 -cert api.crt -key api.key -www &
sleep 1
curl -sk --cacert ca.crt --resolve api.lab.local:8443:127.0.0.1 https://api.lab.local:8443/ | head -3
curl -s  --cacert ca.crt --resolve wrong.lab.local:8443:127.0.0.1 https://wrong.lab.local:8443/ ; echo "exit=$?"
kill %1
```

**You should see:** The first request succeeds; the second fails with a hostname/SAN error.

**Why it matters:** Clients match SANs, not the common name — now you've watched it happen.

---

## Exercise 7: Read a cert-manager setup without a cluster

**Goal:** Know the objects you would debug, in order (Q10).

**Steps:** Write the Certificate and ClusterIssuer manifests, then list your debug order on paper: Certificate → CertificateRequest → Order → Challenge.

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: you@example.com
    privateKeySecretRef: { name: letsencrypt-prod-key }
    solvers:
      - http01: { ingress: { class: nginx } }
```

**You should see:** You can explain why a stuck Challenge usually means DNS or ingress routing, not cert-manager.

**Why it matters:** Naming the debug order is what separates experience from memorised YAML.

---

## Exercise 8: Choose HTTP-01 vs DNS-01 for three cases

**Goal:** Pick the right ACME challenge per scenario (Q9).

**Steps:** Decide, then justify in one sentence each: (a) public `www.example.com` behind an ingress, (b) wildcard `*.example.com`, (c) internal-only `admin.internal` with public DNS.

**You should see:** (a) HTTP-01 is fine; (b) DNS-01 is required for wildcards; (c) DNS-01, because the CA can't reach the host over HTTP.

**Why it matters:** This is a favourite follow-up question after "how does Let's Encrypt work?"

---

## Exercise 9: Write the expiry runbook

**Goal:** Turn Q13 and Q14 into a one-page runbook.

**Steps:** Write `runbook.md` with: how expiry is detected (outside probe, 30/14/3-day alerts), the inventory fields (hostname, owner, issuer, expiry), the confirm command from Exercise 1, the re-issue path for your stack (cert-manager / certbot / ACM), and the verify-from-outside step.

**You should see:** A runbook a tired engineer could follow at 3 AM without guessing ownership.

**Why it matters:** "I'd automate and alert with an owner" is the answer; the runbook proves you mean it.
