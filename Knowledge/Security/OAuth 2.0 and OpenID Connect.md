---
type: concept
domain: Security
level: intermediate
tags: [concept, security, identity]
updated: 2026-12-18
---

# OAuth 2.0 and OpenID Connect

> **OAuth 2.0** lets an application get a token to act for a user without seeing their password. **OpenID Connect (OIDC)** adds identity on top: an **ID token** saying who signed in. Together they're how "Sign in with …" and single sign-on work.

## Why it matters
Every modern login — corporate SSO, Google, GitHub — is OIDC. Understanding the **authorization code flow** lets you debug sign-in loops, configure any identity provider and reason about tokens and their lifetimes.

## How it works
Actors: the **user**, the **client** (the app: homelab-ui, Grafana, Argo CD), the **identity provider / authorization server** (Keycloak).

The authorization code flow with PKCE:
1. The client redirects the browser to the provider's `/authorize` with `client_id`, `redirect_uri`, `scope=openid email profile`, and a **code challenge** (hash of a random secret — PKCE).
2. The user signs in **at the provider** (the app never sees the password).
3. The provider redirects back to `redirect_uri?code=…`.
4. The client exchanges the code + the PKCE verifier at `/token`, with its client secret if it has one. A **public client**, such as a single-page app, has no secret: PKCE alone proves it started the flow.
5. It gets an **ID token** (a signed JWT: who, when, for which client), an **access token** (to call APIs, short-lived), a **refresh token** (to get new ones).

- **Discovery**: `/.well-known/openid-configuration` lists the provider's endpoints and keys.
- **Scopes** and **claims** say what the client gets (`email`, `groups`, roles…).
- **JWT**: `header.payload.signature`, base64url; verify the signature with the provider's public keys (JWKS).

## In our projects
- **Keycloak** is the provider: realm `homelab` at `https://keycloak.<tailnet>/realms/homelab`, rendered as code by the `keycloak` chart from the apps registry ([[Homelab gateway and sign-in]]).
- **homelab-ui** is the public client `portal`: authorization code with PKCE (`S256`) through `oidc-client-ts`, no client secret, silent renewal. Its access tokens carry the audience `homelab-api`, the realm roles and the groups.
- **Grafana, Argo CD and OpenBao** are confidential clients with their own secret (in OpenBao at `oidc/<client>`). Grafana maps `homelab-admins` to Admin and everyone else to Viewer.
- **Apps** are resource servers: they check the access token and never see a password ([[Access tokens and resource servers]]). An app with `client.roles` is also a client of its own and uses the client-credentials grant.
- Access tokens live 5 min (`accessTokenLifespan: 300`); sessions 8 h. New accounts must set their own password and TOTP.

## Pitfalls we met
- The issuer is the public name, and every client must reach it. Grafana, Argo CD and OpenBao discover Keycloak at `https://keycloak.<tailnet>` through their node's Tailscale, which is why [[CoreDNS]] forwards the tailnet's zone.
- Redirect URIs must match exactly what's registered in the client.

## Check yourself
1. Why does the code go through the browser but the token exchange not?
> [!success]- Answer
> The browser is the only way to bring the user back to the client after signing in, but anything in the browser can leak (history, logs, extensions). So only a one-time code goes through it. The tokens come from a call to `/token` that needs the PKCE verifier, which never left the client, and the client secret for a confidential client.
2. What does PKCE protect against?
> [!success]- Answer
> A stolen authorization code: without the verifier, which never left the client that started the flow, nobody else can exchange it for tokens.
3. ID token vs access token: who is each for?
> [!success]- Answer
> The ID token is for the client: it tells the app who signed in, when, and for which client. The access token is for APIs: the client sends it to a resource server to act for the user, which checks it.

## Go further
- [OAuth 2.0 simplified](https://www.oauth.com/) (Aaron Parecki) — the clearest introduction.
- [OpenID Connect: how it works](https://openid.net/developers/how-connect-works/).
- [PKCE](https://oauth.net/2/pkce/), [jwt.io](https://jwt.io/) to decode tokens.
- [Keycloak docs](https://www.keycloak.org/documentation).
