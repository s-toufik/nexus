---
type: concept
domain: Kubernetes
level: intermediate
tags: [concept, kubernetes, security]
updated: 2026-12-18
---

# Pod security context

> Settings that limit what a container's processes may do on the node: which user they run as, which Linux capabilities and system calls they get, whether they can write their own files or gain privileges.

## Why it matters
Containers share the node's kernel. A container running as root with every capability is one kernel bug away from the node. Hardening limits the damage of a compromised app — it's cheap and it's what security reviews look for first.

## How it works
| Setting | Means |
|---|---|
| `runAsNonRoot`, `runAsUser`, `runAsGroup` | Not UID 0; a fixed unprivileged user |
| `readOnlyRootFilesystem` | The image's files can't be modified (malware can't drop binaries); writable paths via `emptyDir` |
| `allowPrivilegeEscalation: false` | No setuid tricks to become root |
| `capabilities.drop: [ALL]` | Root's powers are split into ~40 capabilities; drop them all, add back only what's needed |
| `seccompProfile: RuntimeDefault` | Blocks dangerous system calls |
| `privileged` | Everything off — avoid |

Kubernetes' **Pod Security Standards** (`privileged`, `baseline`, `restricted`) bundle these levels.

## In our projects
- Every namespace has a **Pod Security** level, enforced at admission: `restricted` everywhere except `tailscale`, `monitoring` and `telemetry`, which need host access ([[Homelab security model]]). A pod that asks for more is refused before it exists.
- The `app` chart sets `runAsNonRoot` with the app's `user` (1000 by default), `RuntimeDefault` seccomp, no privilege escalation, `drop: [ALL]`, a read-only root file system and no service-account token on every container ([[kube-charts]]).
- The homelab's own charts do the same: Keycloak runs as 1000, llama-swap and the MCP servers as 10001, the OpenBao snapshot as 65532.
- homelab-ui's nginx listens on 8080 as user 101, so it needs no capability at all; the Service maps port 80 to it.

## Pitfalls we met
- `readOnlyRootFilesystem` breaks apps that write to `/tmp` or `$HOME` → the app chart's `writablePaths` mounts an `emptyDir` on each (`/tmp` by default; nginx also needs `/etc/nginx/conf.d`).
- The wrong `runAsUser` gives "permission denied" on a volume created by another UID; `fsGroup` makes the volume writable by the pod's group.

## Check yourself
1. homelab-ui serves HTTP. Why does it listen on 8080 rather than 80, and what would 80 cost?
> [!success]- Answer
> Listening on a port below 1024 is a privileged operation, and the chart drops every capability. On 80 it would need `NET_BIND_SERVICE` back, one more power for an attacker who breaks in. On 8080 it needs none, and the Service still offers port 80 to its callers.
2. What does `readOnlyRootFilesystem` protect against?
> [!success]- Answer
> Changes to the image's files: an attacker or a bug can't replace binaries, drop tools or alter config inside the container. Only the paths you mount as writable can change.

## Go further
- [Configure a security context](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/).
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/).
- [Linux capabilities (man 7)](https://man7.org/linux/man-pages/man7/capabilities.7.html).
