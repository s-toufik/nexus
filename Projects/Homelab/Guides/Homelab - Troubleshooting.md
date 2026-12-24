---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-24
---

# Homelab - Troubleshooting

> Symptom, where to look, what fixes it.

**Where:** your Mac · **All guides:** [[Homelab guides]]

| Symptom | Look | Fix |
|---|---|---|
| An address doesn't answer | `kubectl --context homelab get ingress -A`; the Service in the Tailscale admin console | host `<name>.<tailnet>`, the `lib.ingress` annotations; delete the Ingress and Argo CD recreates it |
| `Invalid username or password` on Keycloak | the address bar shows `/admin/master/` | sign in at `https://keycloak.<tailnet>/realms/homelab/account` or on the portal |
| A Service waits for approval | the admin console, Services | its tag must be in `autoApprovers.services` |
| An application is `Degraded` | `kubectl --context homelab -n argocd get application <app> -o jsonpath='{.status.health}'` | usually a missing secret: [[Homelab - Manage secrets]] |
| `CreateContainerConfigError` | `kubectl --context homelab -n <ns> describe pod <pod>` | the Secret it names is missing |
| An ExternalSecret fails | `kubectl --context homelab -n <ns> get externalsecret <name> -o jsonpath='{.status.conditions[0].message}'` | store the path, then force a sync |
| A PushSecret fails with 403 | `kubectl --context homelab -n external-secrets logs deploy/external-secrets` | `make openbao` |
| The secret store isn't ready | `kubectl --context homelab get clustersecretstore openbao` | `make openbao` |
| The toolbox logs `MCPError: Server returned an error response` for an MCP server | `kubectl --context homelab -n apps port-forward svc/agent-toolbox 18001:80`, then `curl -s http://127.0.0.1:18001/actuator/health` | the server refuses the Host header (`403 forbidden: host not allowed`): list `<name>.<namespace>.svc:<port>` in its `--allowed-hosts` |
| `invalid_request: Missing parameter: code_challenge_method` on signing in | `kubectl --context homelab -n identity logs deploy/keycloak --since=1h \| grep LOGIN_ERROR` | every platform client requires PKCE, so the tool must send it; after a client changes, clear the tool's cookies or use a private window |
| `You don't have access to this` on a portal page | `kubectl --context homelab -n identity logs job/keycloak-realm --tail=20` | the role exists once the realm job has run; sign out of the portal and in again |
| `sign in to OpenBao first`, or `403 permission denied` from `bao` | `BAO_ADDR=https://bao.<tailnet> bao token lookup` | the sign-in lasts 1 hour: `make login` |
| OpenBao is sealed | `BAO_ADDR=https://bao.<tailnet> bao status` | check the Secret `openbao-seal`; restart `openbao-0` |
| PostgreSQL never starts, "Permission denied" stopping | `ssh root@<worker>.<tailnet> 'dmesg \| grep apparmor=\"DENIED\"'` | k3s v1.37.4 or newer, then reboot: [[Homelab - Keep the servers running]] |
| A node is `NotReady` | `ssh root@<server>.<tailnet> journalctl -u k3s -n 100` | its Tailscale; `make servers LIMIT=<server>` |
| A worker can't join | the `make servers` output | the control plane must be `Ready`; run it again |
| No Slack message after a deployment | `kubectl --context homelab -n argocd logs deploy/argo-cd-argocd-notifications-controller --since=1h` | the secret `argocd-notifications-secret` must be synced from `alerting` `slackWebhook`; the root application needs its label `homelab/kind=root`: `make unpin` |
| The toolbox crashes at boot with `ValueError: 'for' is not a valid parameter name` | `make logs APP=agent-toolbox` | an MCP tool's parameter isn't a Python name: agent-toolbox 2.0.3 or newer, on pycraftcore 9.1.1 or newer ([[2026-12-20 Toolbox crash on Grafana tool parameters]]) |
| A console answers `403 Forbidden` after signing in | `kubectl --context homelab -n consoles logs deploy/<name> --since=1h` | the account must be in `homelab-admins`; sign out of Keycloak and in again so the token carries the group |
| Headlamp signs in but lists nothing, or says `Unauthorized` | `ssh root@<server>.<tailnet> journalctl -u k3s --since '10 min ago' \| grep -i 'jwt\|oidc'` | the API server must trust Keycloak: [[Homelab - Open a platform UI#1. Let the Kubernetes API trust Keycloak (once)]] |
| Kafka UI shows the cluster offline | `kubectl --context homelab -n kafka get kafkauser kafka-ui` | the KafkaUser must be `Ready` and `kafka-user-kafka-ui` synced; `make restart APP=kafka-ui` |
| Open WebUI answers `400` on signing in | `kubectl --context homelab -n chat logs statefulset/open-webui --since=10m \| grep -i oauth` | the account must be in `homelab-users` or `homelab-admins`; the secret `open-webui` must be synced from `oidc/open-webui` |
| The chat lists no model | `kubectl --context homelab -n chat logs statefulset/open-webui --since=10m \| grep -i 'connection error'` | chat-bridge must run in `apps` and its NetworkPolicy admit `chat`: `make restart APP=chat-bridge` |
| An agent answers `no role` in the chat | Keycloak, the account's groups | give the account the role `agent:<name>` through its group, then sign out of Open WebUI and in again |
| Pods can't resolve tailnet names | `kubectl --context homelab -n kube-system get configmap coredns-custom -o yaml` | the `tailscale-config` application must be synced |

## If it goes wrong
- Still stuck: read [[Homelab failure modes]], then the component's logs in Grafana.

## Why it works
- [[Homelab failure modes]].
