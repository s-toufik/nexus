---
type: log
date: 2026-12-18
projects: ["[[Homelab]]"]
tags: [log, homelab, kubernetes, gitops, openbao]
---

# 2026-12-18 Homelab rebuilt as one cluster

## What we did
- **One cluster on two servers.** The hub and workloads clusters, and the proxies that linked them, are gone. The control plane runs delivery, secrets and observation behind a taint; the worker runs the apps and their data ([[Homelab cluster and network]], [[Homelab decisions]]).
- **Servers from zero with [[Ansible]].** Both servers rebuilt with `make servers`. Fixed on the way: each host now names its own `ansible_host`, so tasks delegated to the control plane run there; a worker waits for the join token before reading it.
- **Delivery.** homelab-infra **2.0.1** released; Argo CD follows the newest tag ([[Homelab deployment]]).
- **Tailnet addresses.** Every Ingress advertises in HTTP redirect mode, which ends the certificate-approval deadlock; hosts are full `<name>.<tailnet>` names ([[Tailscale Kubernetes operator]]).
- **Secrets.** `make openbao` initialises and configures [[OpenBao and External Secrets|OpenBao]] over kubectl; the audit device is declared in its configuration; External Secrets may create and update metadata, so generated passwords are pushed ([[Homelab secrets]]).
- **k3s v1.37.4.** Its containerd fixes AppArmor's stacked profiles, which blocked signals inside a container and crash-looped PostgreSQL. Both servers rebooted after the upgrade ([[AppArmor]]).
- **Running.** Both nodes `Ready`; every address answers over HTTPS; PostgreSQL, OpenBao and etcd back up to Garage ([[Object storage and Garage]]).
- **Docs.** homelab-infra's README, DevOps guide and Q&A, kube-charts' READMEs, the 11 [[Homelab]] architecture notes, every guide ([[Homelab guides]]), the decisions, the canvas, four drawings, six concept notes and [[Path - Tour of the homelab]] rewritten for the homelab as it runs today.

## Next
Replaces the Next list of [[2026-12-11 Tasker becomes one service, notifications on Slack]].
- [ ] Move `~/.homelab/openbao-init.json` into the password manager, then delete it.
- [ ] Create your account with `make user-add`, sign in, set the password and TOTP, then `make login`.
- [ ] Create the Grafana `mcp` service account token; store `alerting`, `apps/notification-service`, `apps/agent-runtime` and `mcp/grafana` with `make secret-set`.
- [ ] Remove the old Tailscale devices and the old Garage buckets and keys; delete the old kube contexts.
- [ ] Add a restore switch to the `postgres` chart.
- [x] Drop the old cluster name from the app chart's default and description ([[2026-12-18 App chart 1.0.1]]).
- [ ] Rewrite the learning paths and Knowledge notes that still describe the previous homelab (helmfile, Caddy, oauth2-proxy, PostgREST, MongoDB).
- [ ] Retake homelab-ui's screenshots once your account exists.
