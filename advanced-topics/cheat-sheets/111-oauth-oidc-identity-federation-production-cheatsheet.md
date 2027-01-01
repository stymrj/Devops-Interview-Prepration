# OAuth 2.0, OIDC & Identity Federation in Production — Cheat Sheet

## The three tokens

| Token | Sent to | Lifetime | Job |
|---|---|---|---|
| Access token | The API | Minutes | Authorises API calls, carries scopes |
| ID token | The client only | Minutes | Says who signed in (OIDC) |
| Refresh token | Authorisation server | Hours–days | Gets new access tokens, rotate on use |

## Rules that decide interviews

- **OAuth = authorisation, OIDC = authentication on top.** "Login with OAuth" is really OIDC.
- **Authorisation code + PKCE is the default flow** for web, mobile and SPAs. Implicit flow is deprecated.
- **Validate JWTs properly:** signature via JWKS, then `iss`, `aud`, `exp`. Never trust the `alg` header blindly.
- **Cache the JWKS**, refresh on unknown `kid` — key rotation is normal, not an incident.
- **Rotate refresh tokens; reuse means theft** — revoke the whole family.
- **Scopes gate capabilities, not records.** Ownership checks stay in the app.
- **Federation = trust an IdP** instead of storing passwords; you gain SSO/MFA and inherit its outages.
- **OIDC by default, SAML when enterprise demands it.** Never hand-roll either protocol.
- **Workload identity federation** swaps stored cloud keys in CI for short-lived OIDC tokens pinned by subject claim.
- **Passkeys/WebAuthn** remove the shared secret; the recovery flow becomes the weak point.

## Commands

```bash
curl -s https://issuer/.well-known/openid-configuration | jq .   # discovery document
curl -s https://issuer/.well-known/jwks.json | jq '.keys[].kid'  # signing keys
echo "$TOKEN" | cut -d. -f2 | tr '_-' '/+' | base64 -d | jq .    # decode JWT payload
date -u                                                          # clock skew breaks exp checks
```

## Failure patterns

| Symptom | Likely cause |
|---|---|
| `invalid_grant` on code exchange | Code reused, expired, or PKCE verifier mismatch |
| `redirect_uri_mismatch` | Registered URI differs by even one character |
| Tokens rejected right after IdP change | Signing key rotated, JWKS cache stale |
| Intermittent `exp` failures | Clock skew between issuer and API |
| Everyone logged out at once | Client secret expired, or IdP outage |
| Refresh works once, then fails | Rotation working as designed — client stored the old token |
