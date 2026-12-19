---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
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
| Pods can't resolve tailnet names | `kubectl --context homelab -n kube-system get configmap coredns-custom -o yaml` | the `tailscale-config` application must be synced |

## If it goes wrong
- Still stuck: read [[Homelab failure modes]], then the component's logs in Grafana.

## Why it works
- [[Homelab failure modes]].
