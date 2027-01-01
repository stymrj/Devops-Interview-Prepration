# OAuth 2.0, OIDC & Identity Federation in Production — Hands-On Lab

Work through these on a laptop or Linux VM. Each exercise should take 5–10 minutes. Use a public demo issuer or your own test tenant — never experiment with production credentials.

## Exercise 1: Read a discovery document

Every OIDC provider publishes its endpoints in one place. Fetch one and find the key fields.

```bash
curl -s https://accounts.google.com/.well-known/openid-configuration | jq '{issuer, authorization_endpoint, token_endpoint, jwks_uri}'
```

**Check:** You can say what each of those four fields is used for.

## Exercise 2: Inspect the JWKS

Fetch the signing keys your API would validate tokens against.

```bash
curl -s https://www.googleapis.com/oauth2/v3/certs | jq '.keys[] | {kid, kty, alg}'
```

**Check:** You can explain why there is more than one key, and what `kid` matching does during rotation.

## Exercise 3: Generate a PKCE pair

Create the verifier and challenge exactly as a client would.

```bash
verifier=$(openssl rand -base64 48 | tr '+/' '-_' | tr -d '=')
echo -n "$verifier" | openssl dgst -sha256 -binary | openssl base64 | tr '+/' '-_' | tr -d '='
```

**Check:** You can explain why the challenge can travel in the browser but the verifier cannot.

## Exercise 4: Decode a JWT by hand

Take any sample JWT (from a demo issuer, not production) and split it into its three parts.

```bash
echo "$TOKEN" | cut -d. -f2 | tr '_-' '/+' | base64 -d 2>/dev/null | jq .
```

**Check:** You can find `iss`, `aud`, `exp` and `sub`, and say which ones your API must check.

## Exercise 5: Spot the token mix-up

Write down, for your own stack, where the ID token and access token each go. Then search your codebase or config for anywhere an ID token is sent to an API.

```bash
grep -rn "id_token" . --include='*.py' --include='*.js' --include='*.ts' | head
```

**Check:** Every hit is either reading identity claims in the client, or a bug you have now noted.

## Exercise 6: Break validation on purpose

Using a JWT library or an online decoder offline, change one character in a token's payload and try to validate it. Then try an expired token.

**Check:** Both fail, and you can name which check caught each one.

## Exercise 7: Map a federation trust

Pick a CI-to-cloud setup (for example GitHub Actions to AWS) and write out the trust chain: issuer, subject claim, audience, role.

```bash
# In a workflow, this permission is what allows requesting the OIDC token:
grep -A2 '^permissions:' .github/workflows/*.yml
```

**Check:** You can state exactly which repo and branch the subject claim pins.

## Exercise 8: Check clock skew

Token validation quietly depends on synchronised clocks. Compare yours with a known source.

```bash
date -u
curl -sI https://accounts.google.com | grep -i '^date:'
```

**Check:** The two are within a few seconds, and you know what error users see when they are not.

## Exercise 9: Audit redirect URIs and secrets

List the redirect URIs and client secrets registered for one app you own. Remove anything stale, and note when each secret expires.

**Check:** Every redirect URI is exact-match (no wildcards), and no secret is past its rotation date.
