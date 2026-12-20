---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-20
---

# Homelab - Open a platform UI

> Reach Headlamp, Kafka UI, Prometheus, Alertmanager, Alloy or llama-swap, signed in with Keycloak.

**Where:** your Mac, in homelab-infra, then the browser · **All guides:** [[Homelab guides]]

## 1. Let the Kubernetes API trust Keycloak (once)
1. Apply the API server's authentication configuration, which Headlamp needs. k3s restarts:
   - `make servers LIMIT=control_plane`
   - raw: `cd ansible && uv run ansible-playbook playbooks/servers.yml --limit control_plane`
2. Check: `ssh root@<server>.<tailnet> grep authentication-config /etc/rancher/k3s/config.yaml` → one line.

## 2. Open a UI
1. Open `https://homelab.<tailnet>/platform` with an account in `homelab-admins`.
2. Pick a card: Headlamp (Cluster), Kafka UI (Data), Prometheus, Alertmanager, Alloy metrics, Alloy receiver (Observability), llama-swap (AI).
3. Check: the card opens `https://<name>.<tailnet>`, Keycloak signs you in once per session, and the UI shows its data.

## 3. Check every address
1. Run: `for name in headlamp kafka-ui prometheus alertmanager alloy alloy-receiver llm; do curl -s -o /dev/null -w "$name %{http_code}\n" https://$name.<tailnet>/; done`
2. Check: each prints `302` (to Keycloak) or `200`.
3. Check with an account of `homelab-users`: `403 Forbidden` from the consoles, no role in Kafka UI, no access in Headlamp.

## If it goes wrong
- A console answers `403 Forbidden` for an admin: sign out of Keycloak and in again, so the token carries the group ([[Homelab - Troubleshooting]]).
- Headlamp signs in but lists nothing: step 1 hasn't run on the control plane.
- An address doesn't answer: its Ingress and Tailscale Service ([[Homelab - Troubleshooting]]).

## Why it works
- [[Homelab gateway and sign-in#The platform UIs]] — the two ways a UI signs in, and how Headlamp acts as you.
- [[OAuth 2.0 and OpenID Connect]], [[RBAC]], [[Reverse proxy]].
