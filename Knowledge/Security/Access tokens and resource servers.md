---
type: concept
domain: Security
level: intermediate
tags: [concept, security, identity]
updated: 2026-12-18
---

# Access tokens and resource servers

> An API that trusts no proxy and no header: every request carries an **access token**, a JWT signed by the identity provider, and the API (the **resource server**) checks it itself: who signed it, for whom it was issued, until when, and which roles it carries.

## Why it matters
An API that believes an identity header is only as safe as every path that reaches it. A token checked by the API itself holds wherever the request comes from: through the front door, from another pod, or from a script. It is how APIs are secured in most companies, and it makes service-to-service calls use the same rule as people.

## How it works
```text
 caller ── Authorization: Bearer <JWT> ──► API
                                            1. header: algorithm accepted, key id
                                            2. signature: the provider's public key (JWKS, cached)
                                            3. iss = the issuer it trusts
                                            4. aud contains its audience
                                            5. exp in the future, sub and iat present
                                            6. the role it requires is among the token's roles
                                            ▼
                                     401 if 1–5 fail · 403 if 6 fails · else serve
```
- **JWKS**: the provider publishes its public keys at a URL. The API downloads them once and refreshes them when it meets an unknown key id, so it can check tokens without calling the provider per request.
- **Audience** (`aud`): who the token is for. Without the check, a token issued to another application could be replayed here.
- **Roles** live in a claim (Keycloak: `realm_access.roles`). Authorisation is a set lookup, not a call.
- **Short lifetimes**: a stolen access token works only for minutes. The client renews it with a refresh token, or silently in the browser.
- **Service to service**: a service with its own client asks for a token with the **client-credentials grant** (`client_id` + secret at `/token`), and calls the other service with it.
- **401 or 403**: 401 means "who are you?", the token is missing or invalid. 403 means "I know you, and no": the token is fine but lacks the role.

## In our projects
- Every app in the [[Homelab]] is a resource server. The app chart gives it `OIDC_ISSUER`, `OIDC_JWKS_URL` (Keycloak's in-cluster Service), `OIDC_AUDIENCE` (`homelab-api`) and `APP_REQUIRED_ROLE` from its `role` in the apps registry ([[Homelab gateway and sign-in]]).
- pycraftcore implements the check once: `JwksTokenVerifier` in `pycraftcore.oidc` verifies the algorithm, signature, issuer, audience and required claims, then reads the roles and groups. `JsonWebKeySet` caches the keys.
- `ClientCredentialsTokenProvider` and `AccessTokenAuth` (an `httpx.Auth`) fetch and attach a client-credentials token. The supervisor agent calls the specialists with one, and [[Tasker]] calls the agents with one.
- homelab-ui is a public client: it signs the person in with PKCE through `oidc-client-ts`, keeps the session in the tab, and sends `Authorization: Bearer` on every `/api/…` call.

## Pitfalls we met
- **The issuer must match exactly.** Apps verify against the public name `https://keycloak.<tailnet>/realms/homelab`, the one in the tokens, even though they fetch the keys from Keycloak's in-cluster Service.
- **A role is not a group.** Groups (`homelab-admins`) bundle roles. An app checks the role it needs (`app:tasker`), so who holds it can change in Keycloak without touching the app.

## Check yourself
1. A token signed by Keycloak was issued for Grafana. Why does an app refuse it?
> [!success]- Answer
> Its `aud` doesn't contain `homelab-api`. The signature proves who issued it, not who it was meant for. Accepting it would let anything that ever got a Grafana token call the apps.
2. Why do apps fetch the JWKS from inside the cluster but check the public issuer?
> [!success]- Answer
> The keys are the same wherever you download them, so the shortest path is fine. The issuer is a claim inside the token, and the token was issued at the public address the browser used. The check compares strings, so it must be that public name.
3. A user gets 403 from `/api/kitchen`. What's wrong, and where do you fix it?
> [!success]- Answer
> They are signed in (otherwise 401), but their token lacks `app:kitchen`. Give them the role or a group that has it in Keycloak: `make user-add … GROUP=…`, or `userRoles` in the `keycloak` chart for every user. Nothing changes in the app.

## Go further
- [RFC 9068: JWT profile for access tokens](https://datatracker.ietf.org/doc/html/rfc9068).
- [OAuth 2.0 client credentials](https://www.oauth.com/oauth2-servers/access-tokens/client-credentials/).
- [Keycloak: audience support](https://www.keycloak.org/docs/latest/server_admin/#audience-support).
- Related: [[OAuth 2.0 and OpenID Connect]], [[Least privilege and defence in depth]].
