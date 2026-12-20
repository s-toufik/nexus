---
type: log
date: 2026-12-20
projects: ["[[Homelab]]", "[[Homelab UI]]"]
tags: [log, homelab, security, keycloak, platform]
---

# 2026-12-20 Platform UIs on the portal

## What we did
- **Every infrastructure tool with a UI is on the portal's Platform page**, for `homelab-admins` (homelab-infra 2.4.0):
  - **Kafka UI** (kafbat chart): public Keycloak client `kafka-ui` with PKCE, role `homelab-admins` from the `groups` claim, the cluster read only, read as the KafkaUser `kafka-ui`.
  - **Headlamp**: public client `headlamp` with PKCE; no rights of its own. The k3s API server trusts Keycloak ID tokens for the audience `headlamp` (`/etc/rancher/k3s/authentication.yaml`, prefix `oidc:`), and `oidc:homelab-admins` is bound to `cluster-admin`.
  - **The consoles**: the local chart `consoles` puts one oauth2-proxy (client `consoles`, PKCE, `homelab-admins` only) in front of Prometheus, Alertmanager, both Alloy pipelines and llama-swap, from a `consoles:` registry.
- Platform clients list several hosts; a 32-character cookie generator; Kafka users outside the apps registry (`users:`); Prometheus's and Alertmanager's external URLs point at their consoles.
- Checked: `make check` (707 resources, 0 invalid), the Keycloak realm, the Kafka users and both charts rendered by hand.
- Drawing: [[Homelab - Platform UIs on the portal.excalidraw]]. Decisions: [[Homelab decisions]]. Guide: [[Homelab - Open a platform UI]].

## What I learned
- [[OAuth 2.0 and OpenID Connect]]: a public client with PKCE works server-side too: the server keeps the verifier instead of a secret.
- [[RBAC]]: Kubernetes' structured authentication configuration maps a token's claims to a user and groups; a prefix keeps them apart from `system:` names, and the audit log names the person.

## Next
- [ ] Merge `feature/platform-uis` (on top of 2.3.0) into develop and release 2.4.0.
- [ ] `make servers LIMIT=control_plane` so Headlamp can call the API as you.
- [ ] Open each card with an admin account, and once with a `homelab-users` account (refused).
