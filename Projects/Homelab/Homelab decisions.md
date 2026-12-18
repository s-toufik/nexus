---
type: decisions
project: "[[Homelab]]"
tags: [homelab, decisions]
updated: 2026-12-18
---

# Homelab decisions

Why the homelab is built this way, and what was turned down. Newest first. Read one, then ask yourself whether you'd choose the same today.

## 2026-12-18 — k3s v1.37.4 for the AppArmor fix
- **Context:** On Ubuntu 26.04, `kernel.apparmor_restrict_unprivileged_unconfined=1` turns runc's profile change into a stack, `cri-containerd.apparmor.d//&unconfined`. containerd's default profile allowed signals only to its exact label, so processes in one container couldn't signal each other. PostgreSQL could not stop its own server and crash-looped.
- **Decision:** Run k3s v1.37.4, whose containerd 2.3.8 allows signals and ptrace to the stacked label. Reboot each node after the upgrade.
- **Why:** It fixes the cause, where the responsibility is: the runtime's profile. containerd keeps a profile that is already loaded, so the reboot makes the kernel load the new one.
- **Alternatives:** turning the restriction off with the sysctl (weakens a host protection for every process); running PostgreSQL `unconfined` (removes AppArmor from the container that holds the data); loading our own copy of the profile (a patch to maintain against every containerd release).
- **Consequences:** k3s upgrades are a guide of their own, with a reboot. [[AppArmor]] explains the mechanism.

## 2026-12-18 — Ingresses advertise in HTTP redirect mode
- **Context:** Every Tailscale Service but Argo CD stayed at "0 hosts". In HTTPS-only mode, the proxy advertises a Service only once it holds a certificate. The certificate needs the name approved, and auto-approval happens only on advertise: a loop with no way out.
- **Decision:** Every Ingress carries `tailscale.com/http-redirect: "true"` through the shared `lib.ingress` template. The proxy advertises at once, the policy approves by tag, and the certificate follows. Port 80 only redirects.
- **Why:** No human step, and the same for every Ingress.
- **Alternatives:** approving each Service by hand (a manual step on every rebuild); one proxy per Ingress without proxy groups (more devices, more pods).
- **Consequences:** Port 80 is open to members, and only redirects. The policy grants 443 and 80 to `tag:k8s-ingress`.

## 2026-12-18 — One cluster on two servers
- **Context:** The first rebuild had two clusters, hub and workloads, linked by Tailscale proxies: an API proxy, egress proxies and a telemetry intake. It needed per-cluster values, cross-cluster secrets and three kinds of proxy, and it was hard to understand.
- **Decision:** One k3s cluster: the control plane is the k3s server, tainted, and runs delivery, secrets and observation. The worker joins as an agent and runs everything else. Placement is a toleration and a node selector.
- **Why:** Same separation of duties, without anything to link: one Argo CD, one secret store, one API, one values file per component.
- **Alternatives:** two clusters (kept the separation but doubled the moving parts); a single node (no separation: the observer dies with the observed).
- **Consequences:** The control plane is a single point of failure for the API, CoreDNS and delivery. The worker can fail without losing observation.

## 2026-12-18 — Pods reach the tailnet through their node
- **Context:** Grafana, Argo CD and OpenBao must reach `keycloak.<tailnet>` for sign-in, and the probes must call every address.
- **Decision:** CoreDNS forwards the tailnet zone to Tailscale's resolver, and the node's `tailscaled` carries the traffic as `tag:server`. The policy allows `tag:server` → `tag:k8s-ingress:443` and nothing else outside the cluster ports.
- **Why:** No egress proxies or sidecars, and one rule in the policy.
- **Alternatives:** egress proxy groups (more devices and Services to maintain); Tailscale sidecars in each pod (privileged containers everywhere).
- **Consequences:** Every pod on a node shares the node's tailnet identity, so the policy must stay narrow.

## 2026-12-17 — OpenBao is the only home of secrets
- **Context:** Secrets used to come from values files on the Mac and live only in Kubernetes Secrets: no audit, no rotation, no backup.
- **Decision:** OpenBao on the control plane, with Raft storage, a static seal, a daily snapshot and an audit log. External Secrets copies paths into Kubernetes Secrets. The cluster generates every password it can and pushes it once; you give only outside credentials.
- **Why:** One source of truth with policies, an audit trail and a backup; nothing secret in git or on the Mac.
- **Alternatives:** SOPS or Sealed Secrets in git (encrypted, but no audit or rotation, and a key to protect anyway); HashiCorp Vault (same model, not open source); plain Secrets (no source of truth).
- **Consequences:** OpenBao must be up for new Secrets, and its configuration is applied by `make openbao` because it must run first.

## 2026-12-17 — Argo CD follows the newest tag; a deployment is a one-file pull request
- **Context:** Deployments ran `helmfile` from the Mac: nothing recorded what ran, and nothing healed drift.
- **Decision:** The root Application follows `targetRevision: "*"`. Every merge to main is tagged. `make deploy` opens a pull request that changes only `gitops/releases/<chart>.yaml` and merges itself.
- **Why:** Every running state is a named version in git, drift heals itself, and two deployments never conflict.
- **Alternatives:** Argo CD on the main branch (a moving target); Argo CD Image Updater (writes back to git outside review); one shared versions file (every deployment conflicted with the next).
- **Consequences:** A deployment makes a homelab-infra patch release. `make pin` exists to try a branch.

## 2026-12-17 — Ansible configures the servers
- **Context:** The old server was set up by following a long guide by hand.
- **Decision:** Roles `base`, `firewall`, `power`, `tailscale`, `garage` and `k3s`, run from the Mac over Tailscale SSH; `make servers`.
- **Why:** Repeatable, reviewable, and a new or rebuilt server is one command.
- **Alternatives:** the guide by hand (drifts, forgets steps); cloud-init only (runs once, can't converge later).
- **Consequences:** Every server change goes through a role.

## 2026-12-17 — Tailnet-only exposure through the Tailscale operator
- **Context:** A gateway (Caddy with oauth2-proxy) published every tool on one domain, with a forward-auth check in front.
- **Decision:** Each Ingress becomes a Tailscale Service with its own certificate. Keycloak signs people in, and each app checks the token's audience and role itself.
- **Why:** No public surface, no gateway to maintain, and authorisation sits next to the code it protects.
- **Alternatives:** Caddy and oauth2-proxy (a gateway and a session layer to maintain); a public tunnel (an internet surface).
- **Consequences:** Only tailnet members can reach anything, so an account needs a tailnet device and a Keycloak account.

## 2026-12-17 — PostgreSQL only
- **Context:** MongoDB held the agents' conversations, PostgREST served Tasker, and both needed their own operations.
- **Decision:** PostgreSQL for every service, one database and role per consumer. MongoDB and PostgREST are gone.
- **Why:** One database engine to back up, monitor and secure.
- **Alternatives:** keeping MongoDB for documents (JSONB covers the need).
- **Consequences:** The agents store their history in PostgreSQL.

## 2026-12-17 — Garage on the hosts holds the backups
- **Context:** Backups must outlive the cluster, and etcd snapshots need S3 before the cluster exists.
- **Decision:** Garage runs as a systemd service on every server, replication factor 2, one bucket and key per consumer, reached on a node-local address.
- **Why:** Every backup exists on both disks and survives a lost cluster.
- **Alternatives:** MinIO in the cluster (dies with it); a cloud bucket (cost, and data leaves home).
- **Consequences:** Off-site copies are not covered yet.

## 2026-12-17 — Keep main and develop
- **Context:** Changes need a place to stack up and be tried before a release.
- **Decision:** `feature/` and `fix/` branches go into develop; develop goes to main. A `vX.Y.Z-snapshot.N` tag on develop is a snapshot; `vX.Y.Z` on main is a release, deployed automatically.
- **Why:** Releases stay deliberate, and snapshots can still be deployed on purpose.
- **Alternatives:** trunk-based development (turned down: don't propose it again).
- **Consequences:** CI rejects a release tag on develop and a snapshot tag on main.

## 2026-12-17 — Rebuild from scratch
- **Context:** The single-server homelab had grown by patches: helmfile, a gateway, two databases, hand-run setup.
- **Decision:** A greenfield rebuild on two servers, with empty data and no migration of the old one.
- **Why:** A design chosen as a whole, not inherited piece by piece.
- **Alternatives:** migrating the old setup step by step (keeps its shape and its patches).
- **Consequences:** Old accounts, secrets and data were not carried over.
