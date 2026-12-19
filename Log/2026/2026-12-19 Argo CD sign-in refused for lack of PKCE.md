---
type: log
date: 2026-12-19
projects: ["[[Homelab]]"]
tags: [log, homelab, keycloak, argocd]
---

# 2026-12-19 Argo CD sign-in refused for lack of PKCE

## What we did
- **Opening Argo CD ended on `invalid_request: Missing parameter: code_challenge_method`.** Argo CD's redirect to Keycloak carried `client_id`, `state` and the scopes, but no `code_challenge`; the realm requires PKCE (`pkce.code.challenge.method: S256`) from every platform client since the rebuild.
- Argo CD's server-side flow can't send PKCE; its only PKCE option, `enablePKCEAuthentication`, runs the flow in the browser with a public client. So the `argocd` client became public (`public: true` in `platformClients`, `webOrigins +`, redirect `/pkce/verify`), and Argo CD dropped its client secret ([[Homelab decisions]]).
- homelab-infra 2.2.2, keycloak chart 1.0.1, branch `fix/argocd-pkce`.
- Drawing: [[Homelab - Argo CD sign-in and PKCE.excalidraw]].

## What I learned
- [[OAuth 2.0 and OpenID Connect]]: requiring PKCE on the identity provider is only half of it; each client must also send the challenge, and some tools only do so from the browser, as a public client.

## Next
- [x] Merge `fix/argocd-pkce` into develop.
- [x] Release homelab-infra 2.2.2.
- [x] Open Argo CD: Keycloak, then the applications. A try made while v2.2.2 was still syncing got the old error once.
- [ ] Delete the unused `kv/oidc/argocd` from OpenBao.
