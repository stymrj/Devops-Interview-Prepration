# OAuth 2.0, OIDC & Identity Federation in Production Interview Preparation Guide

*How to Answer OAuth, OIDC and Federation Questions Confidently*

**Note for Students:** This guide is written exactly how you should answer in interviews. Practice reading these answers out loud to make them natural when speaking.

---

## Table of Contents

1. OAuth vs OIDC basics
2. Flows and tokens in production
3. Federation for humans and workloads
4. Operating and debugging identity

---

## OAuth vs OIDC basics

### Q1: What is the difference between OAuth 2.0 and OpenID Connect?

**How to Answer:**

"I keep it simple: OAuth 2.0 is about authorisation — letting an app call an API on someone's behalf. OpenID Connect sits on top of OAuth and adds authentication, so the app also learns who signed in. OAuth gives you an access token for the API, while OIDC adds an ID token that describes the user. If someone says they 'log in with OAuth', I gently correct them — that login part is OIDC."

**Key Point:** "OAuth authorises API access; OIDC adds identity on top."

---

### Q2: What are the main roles in an OAuth flow?

**How to Answer:**

"There are four roles I name every time. The resource owner is usually the user, the client is the app asking for access, the authorisation server issues the tokens, and the resource server is the API that accepts them. Keeping those separate in my head makes every flow easier to debug. When a token fails, I first ask which of those four actually rejected it."

**Key Point:** "User, client, authorisation server, API — four distinct roles."

---

### Q3: Access token, ID token, refresh token — what is each one for?

**How to Answer:**

"The access token is what I send to the API, and it should be short-lived and scoped. The ID token is only for the client to know who signed in — I never send it to an API as a credential. The refresh token stays with the client and gets exchanged for new access tokens without bothering the user again. Mixing up ID and access tokens is one of the most common interview traps I see."

**Key Point:** "Access token to the API, ID token to the client, refresh token to the authorisation server."

---

## Flows and tokens in production

### Q4: Why is the authorisation code flow with PKCE the default today?

**How to Answer:**

"In the code flow, the browser only carries a one-time code, and the actual tokens are exchanged over a back channel. PKCE adds a secret verifier that only the real client knows, so even if someone intercepts the code, they cannot redeem it. That is why it works for mobile apps and single-page apps that cannot hide a client secret. The old implicit flow exposed tokens in the URL, so I treat it as deprecated."

```text
code_challenge = BASE64URL(SHA256(code_verifier))
```

**Key Point:** "Code flow plus PKCE keeps tokens out of the browser and binds them to the client."

---

### Q5: How do you validate a JWT access token at the API?

**How to Answer:**

"I check the signature against the issuer's published keys, then the issuer, audience and expiry claims — in that order. I fetch the keys from the JWKS endpoint and cache them, refreshing when I see an unknown key ID. I never trust the algorithm header blindly, because accepting 'none' or confusing HMAC with RSA is a classic attack. If validation is slow or flaky, it is usually key fetching, not the cryptography."

```bash
curl -s https://issuer.example.com/.well-known/openid-configuration | jq .jwks_uri
```

**Key Point:** "Verify signature, issuer, audience and expiry — and cache the JWKS."

---

### Q6: How do you handle refresh tokens safely?

**How to Answer:**

"I rotate refresh tokens on every use, so each one works exactly once. If an old token shows up again, I treat that as possible theft and revoke the whole token family, forcing a fresh sign-in. Refresh tokens also get a longer but still bounded lifetime, tied to the session. Storing them in browser local storage makes me nervous — an httpOnly cookie or a backend-for-frontend pattern is safer."

**Key Point:** "Rotate on every use, and reuse of an old token means revoke everything."

---

### Q7: What do scopes actually control, and what do they not?

**How to Answer:**

"Scopes limit what an access token is allowed to do, like read-only versus write access to an API. They are a coarse permission, not a per-record rule — 'can read orders' is a scope, 'can read only my orders' is application logic. I keep scopes few and meaningful, because a hundred fine-grained scopes become unmanageable fast. Consent screens also get scary when scopes are vague, so naming matters."

**Key Point:** "Scopes gate capabilities; ownership checks still belong in the app."

---

## Federation for humans and workloads

### Q8: What does identity federation mean in practice?

**How to Answer:**

"Federation means my app trusts an external identity provider instead of storing passwords itself. The user signs in once at the provider — Google, Entra ID, Okta — and my app receives a signed assertion about who they are. That gives me single sign-on, central MFA and one place to disable a leaver. The trade-off is that the provider becomes a critical dependency, so its outage is my outage."

**Key Point:** "Federation outsources passwords and sign-in policy to a trusted provider."

---

### Q9: OIDC or SAML for enterprise SSO — how do you choose?

**How to Answer:**

"For new builds I default to OIDC because it is JSON, REST-friendly and works well for mobile and APIs. SAML is older XML, but plenty of large enterprises still standardise on it, so I support it when a customer's IdP demands it. Functionally both federate identity; the difference is mostly ecosystem and tooling pain. I never build either from scratch — a maintained library or the cloud IdP does the protocol work."

**Key Point:** "OIDC by default, SAML when the enterprise customer requires it."

---

### Q10: How does workload identity federation remove long-lived cloud keys?

**How to Answer:**

"Instead of storing an AWS access key in CI, the pipeline presents a short-lived OIDC token that proves which repo and branch it is. AWS verifies that token against the trusted issuer and exchanges it for temporary credentials scoped to one role. The trust policy pins the subject claim, so only my repo's main branch can assume that role. That kills a whole class of leaked-secret incidents, because there is no permanent secret to leak."

```yaml
permissions:
  id-token: write   # lets the job request an OIDC token
  contents: read
```

**Key Point:** "Short-lived federated tokens replace stored cloud keys in CI."

---

### Q11: Where do MFA and passkeys fit into this picture?

**How to Answer:**

"MFA and passkeys strengthen the sign-in at the identity provider, so every federated app benefits without extra work. Passkeys use WebAuthn public-key cryptography, which means there is no shared secret to phish or reuse. As a DevOps engineer, my job is usually enforcing the policy at the IdP and handling recovery flows carefully. Recovery is the weak point — a sloppy reset process quietly undoes strong authentication."

**Key Point:** "Enforce MFA and passkeys centrally at the IdP; guard the recovery path."

---

## Operating and debugging identity

### Q12: Users suddenly cannot sign in — how do you debug it?

**How to Answer:**

"I start by splitting the failure: is the redirect happening, is the code exchange failing, or is the API rejecting tokens? Then I check the boring causes first — expired client secret, changed redirect URI, clock skew breaking expiry checks, and a rotated signing key my cache has not picked up. The authorisation server's error code usually tells me which one it is, if I actually read it. I also check whether the IdP itself is down before blaming my own deployment."

```bash
# clock skew silently breaks exp/nbf validation
date -u && curl -sI https://issuer.example.com | grep -i '^date:'
```

**Key Point:** "Split redirect, exchange and validation — then check secrets, URIs, clocks and keys."

---
