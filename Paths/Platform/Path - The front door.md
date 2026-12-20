---
type: path
track: Platform
time: ~8 h
projects: ["[[Homelab]]", "[[Homelab UI]]"]
tags: [path]
updated: 2026-12-20
---

# Path - The front door

> **Goal:** understand single sign-on end to end — the portal's address, OIDC, tokens, the web attacks each layer stops — and manage accounts.
> **Time:** ~8 h.
> **Before:** [[Path - Networks you can reason about]] · [[Path - Containers and Kubernetes]]. **Then:** [[Path - Security and failure]]. **All paths:** [[Paths]]

## Principles → projects
| Principle | Where it lives in our projects |
|---|---|
| One address, routed by path | the Ingress `portal` at `homelab.<tailnet>`: `/` → homelab-ui, `/api/<app>` → each app |
| A private door before any password | Tailscale Services: only tailnet members reach them, on 443 and 80 |
| OpenID Connect with PKCE | homelab-ui as the public client `portal`; Grafana, Argo CD and OpenBao as confidential clients |
| Every app checks the token itself | `BearerTokenMiddleware`: issuer, signature, audience `homelab-api`, `APP_REQUIRED_ROLE` |
| Service to service with its own identity | the client-credentials grant: tasker-service, the supervisor, the agents → the toolbox |
| Identity configured as code | the `keycloak` chart renders the realm from the apps registry |

## Warm-up (optional, from the paths before)
1. A new member joins the tailnet. Which addresses can they reach, on which ports?
> [!success]- Answer
> Only the ingress proxies (`tag:k8s-ingress`), on 443 and 80: the web addresses, nothing else.

## 1. The door · ~1.5 h

### Learn
**Definitions**
- **Reverse proxy** — receives clients' requests and forwards them to backends; terminates TLS ([[Reverse proxy]]).
- **Ingress** — a Kubernetes object that maps a host and paths to Services; an **Ingress class** names who serves it, here `tailscale` ([[Tailscale Kubernetes operator]]).
- **Path prefix** — a route that matches a path and everything under it: `/api/kitchen` matches `/api/kitchen/v1/recipes`.
- **Resource server** — an API that answers only requests carrying a valid token ([[Access tokens and resource servers]]).

**How it works**
The `portal` chart renders one Ingress from the apps registry: every app with a `path` gets a route to its Service, and `/` goes to homelab-ui. The Tailscale `ingress` proxy serves it as `homelab.<tailnet>`, terminates TLS and forwards each request as it came. The proxy signs nobody in and adds no identity: each app decides from the `Authorization` header.

**Example from our projects** — an entry of the apps registry (`gitops/values.yaml`, excerpt) and the Ingress the portal chart renders from the registry (`gitops/local/portal/templates/ingress.yaml`):
```yaml
apps:
  portal-service:
    path: /api/portal
    role: app:portal
    database: true
```
```text
{{- range $name, $app := .Values.global.apps }}
{{- with $app.path }}
{{- $paths = append $paths (dict "path" . "service" $name "port" $.Values.servicePort) }}
{{- end }}
{{- end }}
{{ include "lib.ingress" (dict "name" "portal" "namespace" .Release.Namespace "host" .Values.host "paths" $paths) }}
```
One registry line gives the app its address, its realm role and its database; nobody edits a proxy configuration.

**Common mistake** — believing the door protects the app. The Ingress forwards every member's request, with or without a token: an app that skipped the token check would be open to the whole tailnet. Every app built on pycraftcore checks it on its API paths.

### Do
1. 👀 `kubectl --context homelab -n apps get ingress portal -o yaml` → the paths, one per app.
2. 👀 `curl -s -o /dev/null -w '%{http_code}\n' -H 'X-Forwarded-User: admin' https://homelab.<tailnet>/api/agents/supervisor/v1/models` → `401`.

### Check
1. Why can't a header like `X-Forwarded-User: admin` get you in?
> [!success]- Answer
> No app reads identity from a header the client could set. Each reads it from the signed access token, and only Keycloak holds the key that signs tokens; without a valid token the app answers 401, whatever else the request says.

## 2. Sign-in with OIDC · ~2.5 h

### Learn
**Definitions**
- **Identity provider (IdP)** — holds accounts and signs people in: Keycloak, realm `homelab` ([[OAuth 2.0 and OpenID Connect]]).
- **Client** — an app that delegates sign-in to the IdP. A **public** client runs where it can't keep a secret (homelab-ui in your browser, `portal`); a **confidential** one runs on a server with a secret (Grafana, Argo CD, OpenBao).
- **Authorization code** — a short-lived code the IdP gives the browser after sign-in, swapped for tokens.
- **PKCE** — the client sends a hash of a random verifier at the start and the verifier at the exchange; a stolen code is useless without it.
- **ID token / access token / refresh token** — who you are / permission to call APIs (5 min here) / get new ones.
- **Issuer** — the IdP's base URL; its `/.well-known/openid-configuration` lists its endpoints.

**How it works**
```text
browser ─► homelab.<tailnet>/ ─► homelab-ui reads /config.json (issuer, client id)
        ─► keycloak.<tailnet>/realms/homelab/…/auth?client_id=portal&code_challenge=…
        ─► password + TOTP ─► back to homelab.<tailnet>/?code=…
homelab-ui ─► Keycloak /token (code + verifier, no secret) ─► ID and access tokens
           ─► renewed in the background while the Keycloak session lasts (8 h)
```

**Example from our projects** — the portal client in the realm (`gitops/local/keycloak/templates/realm.yaml`, excerpt):
```yaml
- clientId: portal
  publicClient: true
  standardFlowEnabled: true
  directAccessGrantsEnabled: false
  redirectUris:
    - https://homelab.<tailnet>/*
    - http://localhost:4200/*
  attributes:
    pkce.code.challenge.method: S256
  defaultClientScopes: [basic, profile, email, roles, groups, homelab-api]
```
1. `publicClient: true` — no secret: anything in a browser can be read.
2. `directAccessGrantsEnabled: false` — the page can't take a password itself; only Keycloak's page sees it.
3. `pkce.code.challenge.method: S256` — Keycloak refuses a sign-in without PKCE.
4. `homelab-api` — the scope that puts the audience `homelab-api` in the access token.

**Common mistake** — a redirect URI not listed on the client: Keycloak answers "Invalid parameter: redirect_uri" and sign-in stops before the password page. That's why `http://localhost:4200` is listed for `make start`.

### Do
1. Private window, network tab (preserve log): sign in to `https://homelab.<tailnet>`; match each request to the flow above.
2. 👀 `curl -s https://keycloak.<tailnet>/realms/homelab/.well-known/openid-configuration | jq '.issuer, .authorization_endpoint, .token_endpoint'`.
3. 👀 Read the realm template: password policy, lockout, the `portal` client and the platform clients.

### Check
1. Why does the portal need PKCE, when Grafana has a client secret?
> [!success]- Answer
> The portal is a public client: its code runs in your browser, where no secret stays secret. PKCE binds the code to the browser that started the sign-in, so a code stolen from a URL or a log can't be swapped for tokens. Grafana exchanges its code from its own server, with a secret nobody else sees.

## 3. Tokens, checked by each app · ~1 h

### Learn
**Definitions**
- **Bearer token** — whoever holds it may use it: it travels in `Authorization: Bearer <token>`, over HTTPS only.
- **JWT** — a token in three parts, `header.payload.signature`; the payload's **claims** say who issued it (`iss`), for whom (`aud`), until when (`exp`), and who you are (`preferred_username`, `groups`, `realm_access.roles`).
- **JWKS** — the IdP's public keys, which verify the signature.
- **Audience** — which APIs a token is meant for: `homelab-api` here.

**How it works**
Every API call from homelab-ui carries the access token. The app fetches Keycloak's JWKS in-cluster, then checks the signature, the issuer (the public name), the audience, the expiry and the role its registry entry names. The token lives 5 minutes; the page renews it in the background while your Keycloak session lasts (8 h), then a `401` asks you to sign in again.

**Example from our projects** — what the app chart gives every app (kube-charts `charts/app/templates/_helpers.tpl`, excerpt) and how kitchen-atelier uses it (`src/bootstrap/application/fastapi/fastapi_api.py`, excerpt):
```text
"OIDC_ISSUER" (printf "https://keycloak.%s/realms/homelab" $tailnet)
"OIDC_JWKS_URL" (printf "%s/certs" $keycloak)
"OIDC_AUDIENCE" "homelab-api"
{{- with .Values.global.app.role }}{{ $_ := set $env "APP_REQUIRED_ROLE" . }}{{ end -}}
```
```python
Middleware(
    BearerTokenMiddleware,
    verifier=verifier,
    protected=[f"{api.base_path}{API_PATH}"],
    required_role=required_role,
)
```
Health and readiness stay open for the probes; everything under the API path needs a token with the role.

**Common mistake** — decoding a JWT and trusting it. The payload is only base64: anyone can write one. Only the signature, checked against the JWKS, makes it a token.

### Do
1. 👀 Copy a token from the browser ([[Agent runtime - Call the API#Get a token]]), then read its claims: `jq -R 'split(".")[1] | gsub("-";"+") | gsub("_";"/") | @base64d | fromjson | {iss, aud, exp, groups, roles: .realm_access.roles}' <<< "$TOKEN"`.
2. 👀 Five minutes later, call `/api/agents/supervisor/v1/models` with the same token → `401`.

### Check
1. Why does an app check the audience, when the signature already proves Keycloak issued the token?
> [!success]- Answer
> The signature proves who issued it, not for whom. Grafana and Argo CD get tokens from the same realm; without the audience check, a token issued to one of them could be replayed against the apps.

## 4. Web attacks it stops · ~1.5 h

### Learn
**Definitions**
- **CSRF** — another site making your browser send a request that carries your credentials ([[CSRF]]).
- **CORS preflight** — an `OPTIONS` request the browser sends before a "non-simple" cross-origin request (an `Authorization` header, PUT/DELETE…); without approval, the real request isn't sent.
- **XSS** — someone else's script running in your page; it could read and use your token.
- **Content-Security-Policy (CSP)** — a header that tells the browser where scripts may come from and where the page may connect.
- **Password hashing** — storing a slow salted hash, never the password ([[Password hashing]]).

**How it works**
The apps know you only by the `Authorization` header, which a browser never adds by itself: CSRF has nothing to ride on. What's left to protect is the token in the page, so homelab-ui's nginx sends a strict CSP.

**Example from our projects** — homelab-ui adds the token itself (`shared/infrastructure/homelab-api.ts`, excerpt), and nginx sends the CSP (`devops/docker/default.conf.template`, excerpt):
```ts
const headers: Record<string, string> = {
  Authorization: `Bearer ${await this.session.accessToken()}`,
  Accept: request.accept ?? 'application/json',
};
```
```text
default-src 'self'; script-src 'self'; connect-src 'self' ${OIDC_ISSUER}/; frame-ancestors 'none'; object-src 'none'
```
Scripts only from the portal itself, calls only to the portal and Keycloak, and no other site may frame the page.

**Common mistake** — loading a script from a CDN "just for one page". Every script in the page can read the token; `script-src 'self'` is what keeps that list to code you shipped.

### Check
1. A page on another site runs `fetch('https://homelab.<tailnet>/api/tasker/v1/…', {method: 'DELETE', credentials: 'include'})`. What happens?
> [!success]- Answer
> The request carries no `Authorization` header, and no cookie identifies you to the app, so tasker-service answers 401. To add your token the page would need to read it, which another origin can't; and the header would make the request non-simple, so the browser would first send a preflight that nobody approves.

## 5. Accounts in practice · ~1 h

### Learn
**Example from our projects** — the realm's password and lockout policy (`gitops/local/keycloak/templates/realm.yaml`, excerpt):
```yaml
bruteForceProtected: true
permanentLockout: false
failureFactor: 5
waitIncrementSeconds: 60
maxFailureWaitSeconds: 900
passwordPolicy: length(12) and notUsername and passwordHistory(5)
accessTokenLifespan: 300
ssoSessionIdleTimeout: 28800
ssoSessionMaxLifespan: 28800
```
12+ characters, not the username, not one of the last 5; after 5 failures the account waits a minute, longer each time, up to 15 minutes; sessions 8 h; access tokens 5 min. Every account also sets up TOTP at its first sign-in.

### Do ✋
1. `make user-add USER=test-junior GROUP=homelab-users` (raw: [[Homelab - Manage accounts#1. Create an account]]) → asks a first password.
2. Sign in with it in a private window: set a new password and TOTP; Tasker, Kitchen, Issues and the assistant appear; Tasker Admin and the admin-only Platform cards don't.
3. Undo: `make user-delete USER=test-junior` (raw: [[Homelab - Manage accounts#3. Delete an account created by mistake]]).

**Milestone:** you can explain SSO, tokens and the web attacks each layer stops to a colleague, and say what each part of the realm and the portal is for. Deep dive: [[Homelab gateway and sign-in]].
