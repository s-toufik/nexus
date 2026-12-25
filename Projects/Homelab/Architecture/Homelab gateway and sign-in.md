---
type: architecture
project: "[[Homelab]]"
order: 5
tags: [homelab, architecture, networking, security]
updated: 2026-12-25
---

# Homelab gateway and sign-in

> Every address is a Tailscale Service with its own certificate: only tailnet members can even reach it. One of them, homelab, routes paths to the apps. Keycloak signs everyone in, and each app checks the token's role. The platform UIs sign in with Keycloak too: by themselves, or behind a small oauth2-proxy when they have no sign-in of their own.

Previous: [[Homelab secrets]] · Next: [[Homelab data]]

**Do it:** [[Homelab - Manage accounts]] · [[Homelab - Add an app]] · [[Homelab - Open a platform UI]] · [[Homelab - Troubleshooting]]

## The addresses
| Address | What | Who gets in |
|---|---|---|
| `https://homelab.<tailnet>` | the portal: homelab-ui at `/`, each app's API under `/api/…` | members, then a Keycloak account |
| `https://keycloak.<tailnet>/realms/homelab/account` | your account: password, TOTP, sessions | members, then a Keycloak account |
| `https://keycloak.<tailnet>` | Keycloak's admin console, realm `master` | the bootstrap administrator only |
| `https://argocd.<tailnet>` | Argo CD | `homelab-admins` |
| `https://grafana.<tailnet>` | Grafana | everyone as Viewer, `homelab-admins` as Admin |
| `https://bao.<tailnet>` | OpenBao | `homelab-admins` |
| `https://headlamp.<tailnet>` | Headlamp: workloads, logs and events, acting as you | `homelab-admins` |
| `https://kafka-ui.<tailnet>` | Kafka UI: topics, messages, consumer groups, read only | `homelab-admins` |
| `https://prometheus.<tailnet>`, `alertmanager`, `alloy`, `alloy-receiver`, `llm`, `llm-gateway` | Prometheus, Alertmanager, the two Alloy pipelines, llama-swap, agent-llm's admin UI, each behind oauth2-proxy | `homelab-admins` |
| `homelab-api.<tailnet>` | Kubernetes API | tailnet admins |

## How an Ingress becomes an address
![[Homelab - How an Ingress becomes a tailnet address.excalidraw]]

1. A chart renders an Ingress with the shared template `lib.ingress`: class `tailscale`, host `<name>.<tailnet>`, and three annotations: proxy group `ingress`, tag `tag:k8s-ingress`, HTTP redirect.
2. The [[Tailscale Kubernetes operator]] configures the `ingress` proxy group to serve it.
3. The proxy advertises the Tailscale Service `svc:<name>` on 443 and 80.
4. The tailnet policy's `autoApprovers.services` approves it, because the proxy carries `tag:k8s-ingress`.
5. Tailscale issues a certificate for `<name>.<tailnet>` ([[TLS and certificates]]).
6. A member opens `https://<name>.<tailnet>`. Port 80 answers with a redirect to HTTPS.

**Why the redirect annotation matters.** In HTTPS-only mode, the proxy advertises the Service only once it holds the certificate. The certificate needs the name to be approved, and approval happens only when the Service is advertised. That is a loop with no way out. In redirect mode, the proxy advertises at once and the loop never starts.

## The portal
The `portal` chart renders one Ingress, `portal`, for the name `homelab`, from the apps registry: `/` → homelab-ui, and each app's `path` → its Service in the `apps` namespace. One name, one certificate and one sign-in cover every app.

## Signing in
```text
 browser ──► https://homelab.<tailnet>/  homelab-ui (public client "portal", PKCE)
    │  redirect                                     ▲ access token (audience homelab-api,
    ▼                                               │ realm roles, groups)
 https://keycloak.<tailnet>/realms/homelab ─────────┘
    password + TOTP

 homelab-ui ──Bearer token──► /api/<app> ──► app
                                     checks: issuer, signature (JWKS, in-cluster),
                                     audience homelab-api, APP_REQUIRED_ROLE
```

- **The realm is code.** The `keycloak` chart renders it from the apps registry: one realm role per app `role:` and per entry of its `extraRoles:` (roles the app checks itself), the groups `homelab-admins` (every role) and `homelab-users` (a chosen set), one service-account client per app with `client:`, the platform clients (`argocd`, `grafana`, `openbao`, `kafka-ui`, `headlamp`, `open-webui`, each with its hosts, redirects and any extra client scopes, such as `homelab-api` for `open-webui`), the client `consoles` made from the consoles registry, and the public client `portal`.
- **Every app gets the same settings** from the app chart: `OIDC_ISSUER` (the public name), `OIDC_JWKS_URL` and `OIDC_TOKEN_URL` (Keycloak's in-cluster Service), `OIDC_AUDIENCE`, and `APP_REQUIRED_ROLE` from its `role`.
- **Service to service.** An app with `client.roles` gets `<app>-oidc`. It asks Keycloak for a token with the client-credentials grant and calls the other app with it.
- **Accounts.** `make user-add` creates a user with a temporary password. At first sign-in they set their own password and TOTP. Sessions last eight hours.

See [[OAuth 2.0 and OpenID Connect]] for the protocol itself.

## The platform UIs
![[Homelab - Platform UIs on the portal.excalidraw]]

```text
 their own Keycloak sign-in                  behind the consoles chart (oauth2-proxy)
 Argo CD · Grafana · OpenBao                 prometheus · alertmanager · alloy
 Kafka UI  (public client, PKCE)             alloy-receiver · llm
 Headlamp  (public client, PKCE)             one shared client "consoles", PKCE
        │                                            │
        └──────────► Keycloak realm homelab ◄────────┘   only homelab-admins gets through

 Headlamp ── your ID token (audience headlamp) ──► Kubernetes API
                                 user oidc:<username>, group oidc:homelab-admins ──► cluster-admin
```

- **Kafka UI** maps the token's `groups` to its role `homelab-admins`, shows the cluster read only, and reads Kafka as its own KafkaUser `kafka-ui` (describe the cluster, read every topic, describe every group). See [[Kafka]].
- **Headlamp** has no rights of its own. It passes your ID token to the Kubernetes API, which trusts the realm for the audience `headlamp`: Ansible writes the API server's authentication configuration (`make servers`), and the Keycloak chart binds the group `oidc:homelab-admins` to `cluster-admin`. The audit log names you, not a shared token. See [[RBAC]].
- **The consoles** are UIs with no sign-in of their own, or one we keep behind Keycloak too: Prometheus, Alertmanager, both Alloy pipelines, llama-swap and agent-llm's admin UI (which then asks for its own `admin` password). The local chart `consoles` reads the `consoles:` registry in `gitops/values.yaml` and gives each one an oauth2-proxy, a Service and an Ingress at `https://<name>.<tailnet>`. The session cookie lasts 8 hours and is refreshed with Keycloak every 5 minutes, so a sign-out or a removed group ends access within 5 minutes. See [[Reverse proxy]] and [[Cookies and sessions]].
- **The portal links to every one.** homelab-ui's Platform page lists `apps.homelab-ui.values.env.PORTAL_LINKS`, a JSON list in homelab-infra with each address built from `{{ .site.tailnet }}` and each repository's GitHub issues from `homelab.github`; the admins' tools are marked `adminOnly`, the apps are the group `Apps` ([[Homelab UI page - Platform]]).
- **The chat calls the agents as you.** Open WebUI (`https://ai.<tailnet>`, namespace `chat`) signs in with the confidential client `open-webui`, whose tokens carry the audience `homelab-api`. It sends your access token to chat-bridge, which sends it on to each agent; the agent checks `agent:<name>` as for any caller ([[Homelab UI chat]]).

## Edge cases
- **Short host names are ignored.** The operator serves only a rule whose host is the full name `<name>.<tailnet>`.
- **Every platform client requires PKCE.** The realm sets `pkce.code.challenge.method: S256` on every platform client, so a tool that doesn't send a code challenge is refused (`Missing parameter: code_challenge_method`). Grafana, OpenBao and the consoles send it from their server with a client secret. Argo CD's server can't, so its client is public and its UI signs in from the browser (`enablePKCEAuthentication`, redirect `/pkce/verify`) ([[2026-12-19 Argo CD sign-in refused for lack of PKCE]]). Kafka UI and Headlamp are public clients whose server sends the PKCE verifier instead of a secret.
- **Platform tools reach Keycloak by its public name.** Grafana, Argo CD, OpenBao, Kafka UI, Headlamp and the consoles discover Keycloak at `https://keycloak.<tailnet>`, through their node's Tailscale ([[Homelab cluster and network]]). So does the Kubernetes API server, from the control plane's own resolver. The policy allows `tag:server` → `tag:k8s-ingress:443` for this.
- **Headlamp needs `make servers` once.** Until the control plane has the authentication configuration, the API server refuses Headlamp's token and Headlamp shows nothing. The prefix `oidc:` keeps Keycloak's names apart from `system:` ones.
- **Two realms, two doors.** Every account lives in the realm `homelab`. The bare Keycloak address redirects to `/admin/`, the console of the realm `master`, where only the bootstrap administrator (`keycloak/admin` in OpenBao) exists: a homelab account gets "Invalid username or password" there.
- **An account is created whole or not at all.** `make user-add` sends the account and its temporary password in one request, so a password the realm's policy refuses (12 characters or more, not the username, none of the last 5) leaves nothing behind ([[Homelab - Manage accounts]]).
- **An old Service keeps its name.** Deleting an Ingress removes its Service. Recreating it soon after can reuse the name only once the old one is gone.

## Check yourself
1. Someone outside your tailnet gets the address of the portal. What stops them?
> [!success]- Answer
> The address resolves only inside the tailnet, and the Tailscale Service accepts connections only from devices the policy allows: members, on 443 and 80. Outside, there is nothing to connect to. Inside, they still need a Keycloak account with TOTP and the app's role.
2. Why does an app check the audience `homelab-api` and not just the signature?
> [!success]- Answer
> A valid signature only proves that Keycloak issued the token. The audience proves it was issued *for these APIs*. Without that check, a token issued to Grafana or Argo CD could be replayed against the apps.
3. A new web tool's Service shows "waiting for approval" forever. What do you check first?
> [!success]- Answer
> Its Ingress: the three `lib.ingress` annotations, especially `tag:k8s-ingress` and HTTP redirect, and a full `<name>.<tailnet>` host. Without the tag, the policy has nothing to approve by. Without the redirect, the proxy may never advertise.

4. An account of `homelab-users` opens `https://prometheus.<tailnet>`. What happens, and where is that decided?
> [!success]- Answer
> It signs in with Keycloak, then oauth2-proxy answers `403 Forbidden`: its `--allowed-group=homelab-admins` checks the token's `groups` claim. The rule lives in the `consoles` chart's values, once for every console, not in Prometheus.
5. Why does Headlamp's own service account have no role binding?
> [!success]- Answer
> Headlamp calls the Kubernetes API with your ID token, so the API checks *your* rights and the audit log names you. A binding for its service account would give every signed-in user the same rights and hide who did what.

## Go further
- [Tailscale Services](https://tailscale.com/kb/1552/tailscale-services)
- [Tailscale operator: ingress with ProxyGroup](https://tailscale.com/kb/1439/kubernetes-operator-cluster-ingress)
- [Keycloak: server administration](https://www.keycloak.org/docs/latest/server_admin/)
- [Kubernetes: structured authentication configuration](https://kubernetes.io/docs/reference/access-authn-authz/authentication/#using-authentication-configuration)
- [oauth2-proxy: Keycloak OIDC provider](https://oauth2-proxy.github.io/oauth2-proxy/configuration/providers/keycloak_oidc)
