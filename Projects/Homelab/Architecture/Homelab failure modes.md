---
type: architecture
project: "[[Homelab]]"
order: 10
tags: [homelab, architecture, operations]
updated: 2026-12-18
---

# Homelab failure modes

> What breaks, what it looks like, and why. Most failures show up first as an Argo CD application that is not Healthy, a pod that is not Running, or a probe alert.

Previous: [[Homelab security model]] · Next: [[Homelab change cookbook]]

**Do it:** [[Homelab - Troubleshooting]] · [[Homelab - Check the homelab]]

## Whole pieces down
| What fails | What you see | What keeps working |
|---|---|---|
| the worker | apps and data down; probes fail; alerts by email and Slack | Argo CD, OpenBao, Grafana, history |
| the control plane | no API, no Argo CD, no OpenBao, no CoreDNS; new connections by name fail on the worker | running pods keep their open connections; only the heartbeat alerts |
| Tailscale on a node | the node goes `NotReady`; the health check restarts `tailscaled`, then reboots | the other node |
| OpenBao sealed | `ExternalSecretFailing`, `OpenBaoSealed`; existing Secrets keep working | every running pod |
| Keycloak | no new sign-ins; tokens already issued work until they expire | the platform, which doesn't need Keycloak to run |
| Garage on one node | `GarageNodeDown`; backups still land on the other node | everything |

## Failures we met, and their cause
| Symptom | Cause | Fixed by |
|---|---|---|
| Services stuck at "0 hosts", waiting for approval | HTTPS-only Ingresses wait for a certificate that waits for approval | the HTTP redirect annotation |
| An Ingress answers 404 | the rule's host was a short name | full `<name>.<tailnet>` hosts |
| A worker can't join: "token not found" | it read the token before the server wrote it | waiting for the file |
| A delegated task talks to the wrong server | the host address came from `inventory_hostname` | explicit `ansible_host` per host |
| `PushSecret` 403 on `kv/metadata/…` | the policy allowed only reads on metadata | create and update on metadata |
| PostgreSQL in `CrashLoopBackOff`, "could not send stop signal: Permission denied" | AppArmor profile stacking blocks signals inside a container ([[AppArmor]]) | k3s v1.37.4, then a reboot |
| llama-swap won't start: "alias must not equal its own model ID" | aliases repeated the model names | removing them |
| OpenBao's audit device can't be enabled | OpenBao refuses audit devices through its API | declaring it in the configuration |

## Check yourself
1. The control plane is down for an hour. Which alerts reach you?
> [!success]- Answer
> Only the heartbeat's: Prometheus and Alertmanager run on the control plane, so they're down too. The healthchecks service stops getting pings and tells you. That's why the heartbeat must be configured.
2. After a fresh build, half the applications are `Degraded`. Is something broken?
> [!success]- Answer
> Probably not: they wait for the secrets only you can give (`alerting`, `apps/…`, `mcp/grafana`). `kubectl get externalsecrets -A` shows which paths are missing.
