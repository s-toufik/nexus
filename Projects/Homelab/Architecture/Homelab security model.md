---
type: architecture
project: "[[Homelab]]"
order: 9
tags: [homelab, architecture, security]
updated: 2026-12-20
---

# Homelab security model

> Defence in layers: the tailnet decides who can reach anything, Keycloak who you are, roles what you may call, Pod Security and NetworkPolicies what a pod may do, OpenBao where every secret lives, and the firewall what reaches a server at all.

Previous: [[Homelab LLM and agent]] · Next: [[Homelab failure modes]]

**Do it:** [[Homelab - Manage accounts]] · [[Homelab - Manage secrets]]

## Layers, outside in
| Layer | Control | Stops |
|---|---|---|
| Reach | tailnet policy: members → ingress 443 and 80; admins → API and SSH; servers → cluster ports | anyone outside the tailnet; members reaching servers or the API |
| Servers | nftables drops what isn't tailnet or cluster traffic; no OpenSSH; Tailscale SSH for admins only | LAN attackers; password guessing |
| Transport | HTTPS with Tailscale certificates; WireGuard between nodes | eavesdropping on any network |
| Identity | Keycloak: password and TOTP, eight-hour sessions | stolen passwords alone |
| Authorisation | one realm role per app; tokens with audience `homelab-api`; Argo CD, OpenBao, Headlamp, Kafka UI and the oauth2-proxy consoles only for `homelab-admins`; the Kubernetes API maps Keycloak groups under the prefix `oidc:` | users and services calling what they shouldn't |
| Workloads | Pod Security `restricted` for apps; non-root, read-only root, no capabilities, no service account token; NetworkPolicy per app | a compromised app escalating or wandering |
| Secrets | generated in the cluster, stored in OpenBao, least-privilege policies, audit log; Secrets encrypted in etcd | secrets in git, shared passwords, silent access |
| Change | everything through git; protected main; signed charts | unreviewed changes |
| Updates | unattended security upgrades; Renovate for charts | known vulnerabilities staying open |

See [[Least privilege and defence in depth]] for the principle.

## Who can do what
| Who | Can |
|---|---|
| tailnet admins | SSH to servers as root, use the Kubernetes API as cluster admin |
| `homelab-admins` | everything in the apps, Argo CD admin, OpenBao admin, Grafana Admin, cluster admin through Headlamp, Kafka UI read only, Prometheus, Alertmanager, Alloy and llama-swap |
| `homelab-users` | the apps their roles allow, Grafana Viewer |
| an app | its own database, Kafka ACLs, the roles of its client |
| External Secrets | create, read, update `kv/*` in OpenBao, nothing else |

## Where privilege is needed, and why
Only `tailscale`, `monitoring` and `telemetry` run as Pod Security `privileged`: proxies need `NET_ADMIN`, and node-exporter and the log collector read the host. Everything they run is declared in git and placed on known nodes.

## Check yourself
1. A member's laptop is stolen, unlocked. What can the thief reach, and what stops them going further?
> [!success]- Answer
> The tailnet addresses, as that device. They still need the member's Keycloak password and TOTP to get past the sign-in, and the member's roles bound what they can call. Remove the device in the Tailscale admin console and disable the account with `make user-disable` to cut both.
2. Why does every Ingress share one tag instead of each app having its own?
> [!success]- Answer
> The policy grants the same thing to all of them: members on 443 and 80, approved automatically. One tag keeps the policy small and the approval automatic. Per-app access is enforced by Keycloak roles behind it, where it can be finer than a network rule.

3. Prometheus has no sign-in of its own. What keeps a `homelab-users` account out of it?
> [!success]- Answer
> Its address is an oauth2-proxy, not Prometheus: the proxy signs you in with Keycloak and lets through only the group `homelab-admins`. Inside the cluster Prometheus still answers anyone who can reach its Service, which is why the apps' NetworkPolicies matter.

## Go further
- [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Tailscale: grants](https://tailscale.com/kb/1324/grants)
