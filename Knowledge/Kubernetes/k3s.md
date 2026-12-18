---
type: concept
domain: Kubernetes
level: beginner
tags: [concept, kubernetes]
updated: 2026-12-18
---

# k3s

> A complete, certified Kubernetes in one small binary, made for single machines and small clusters: same API, same objects, far less memory and setup.

## Why it matters
Full Kubernetes (kubeadm) needs several components to install, upgrade and secure. k3s packs them into one process with sensible defaults, so a laptop can run a real cluster — and everything you learn transfers to big clusters, because the API is the same.

## How it works
- One `k3s server` process runs the API server, scheduler, controllers and kubelet; containerd is built in.
- **Bundled extras** (each can be disabled): CoreDNS ([[CoreDNS]]), Traefik (ingress), ServiceLB (LoadBalancer Services on the node), local-path-provisioner (volumes as folders), metrics-server (`kubectl top`), Flannel (pod network).
- **Config** in `/etc/rancher/k3s/config.yaml`: every CLI flag as a YAML key.
- **Kubeconfig** at `/etc/rancher/k3s/k3s.yaml` — who can read it is admin.
- **Upgrades**: re-run the installer with a new `INSTALL_K3S_VERSION`.

## In our projects
Ansible's `k3s` role writes `config.yaml` on each node ([[Homelab cluster and network]]):
- both: `node-ip` is the node's Tailscale address and `flannel-iface: tailscale0`, so every node address and all pod traffic between nodes ride the tailnet;
- the control plane: `cluster-init` (embedded etcd), a `NoSchedule` taint, `secrets-encryption`, Pod Security admission and an audit log for the API server, etcd snapshots every 6 hours to [[Object storage and Garage|Garage]], and Traefik and ServiceLB disabled (the [[Tailscale Kubernetes operator]] exposes what people reach);
- the worker: `server` and `token` to join the control plane.

The version is pinned in `ansible/inventory/group_vars/all.yml` (`k3s_version`), and the binary is checked against its release checksum ([[Homelab - Keep the servers running]]).

## Pitfalls we met
- Changing `config.yaml` needs a restart of k3s; `make servers` does it, and pods keep running during it.
- A kernel update can need a newer k3s: Ubuntu 26.04 stacks [[AppArmor]] profiles, and only k3s v1.37.4 and newer ship a containerd profile that lets PostgreSQL signal its own processes.
- Images are cached by k3s' containerd: `k3s crictl images` / `rmi` on the node to inspect or remove one.

## Check yourself
1. Which bundled k3s components did we disable, and what replaces each?
> [!success]- Answer
> Traefik, the ingress controller: the Tailscale operator serves Ingresses instead, as tailnet addresses. ServiceLB, which gives LoadBalancer Services an address on the node: nothing is published on a node's address, so nothing needs it.
2. Why is each node's `node-ip` its Tailscale address?
> [!success]- Answer
> Kubernetes records the node's IP in its certificates and its database, and the nodes reach each other through it. The Tailscale address is stable wherever the machine is plugged in, and it's on the one network both servers share. A LAN address would change with the network and wouldn't reach a server elsewhere.

## Go further
- [k3s docs](https://docs.k3s.io/) — start with [Architecture](https://docs.k3s.io/architecture).
- [k3s configuration](https://docs.k3s.io/installation/configuration).
- [k3s secrets encryption](https://docs.k3s.io/security/secrets-encryption).
