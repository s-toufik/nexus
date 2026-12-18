---
type: architecture
project: "[[Homelab]]"
order: 2
tags: [homelab, architecture, kubernetes, networking]
updated: 2026-12-18
---

# Homelab cluster and network

> One k3s cluster spread over two servers that talk only through Tailscale. A taint keeps the control plane for what watches and delivers; every other pod lands on the worker. Pods reach tailnet names through their node's own Tailscale.

Previous: [[Homelab servers]] · Next: [[Homelab deployment]]

**Do it:** [[Homelab - Build the homelab from zero]] · [[Homelab - Add a server]] · [[Homelab - Troubleshooting]]

## One cluster, placed by a taint
![[Homelab - Servers, cluster and placement.excalidraw]]

The control plane runs the [[k3s]] server with embedded etcd. It carries the taint `node-role.kubernetes.io/control-plane:NoSchedule`, so a pod lands there only if it tolerates the taint *and* asks for it with a node selector.

| On the control plane | On every node | On the worker |
|---|---|---|
| Argo CD, OpenBao, Prometheus, Alertmanager, Grafana, Loki, Tempo, blackbox exporter, the Alloy receiver and singleton, the Tailscale operator and its proxies, CoreDNS | node-exporter, Alloy logs (DaemonSets that tolerate the taint) | everything else: PostgreSQL, Kafka, Keycloak, the controllers, the LLM, the apps |

This is why the control plane can still report when the worker fails.

## The k3s configuration
| Setting | Value | Why |
|---|---|---|
| `node-ip` | the node's Tailscale address | every node address is on the tailnet |
| `flannel-iface` | `tailscale0` | pod traffic between nodes rides the tailnet |
| `cluster-init` | server only | embedded etcd, so snapshots work |
| `secrets-encryption` | server only | Secrets are encrypted in etcd |
| `kube-apiserver-arg` | Pod Security config, audit policy and log | baseline admission and an audit trail |
| `etcd-s3` | `<internal-ip>:3900`, bucket `etcd` | snapshots every 6 hours, 28 kept |
| `disable` | Traefik, ServiceLB | exposure is Tailscale's job |
| `server`, `token` | agents only | join `https://<control-plane tailscale ip>:6443` |

## The network
```text
 node A                                            node B
 ┌─────────────────────────┐                      ┌─────────────────────────┐
 │ pod 10.42.0.x           │                      │ pod 10.42.1.x           │
 │   │ cni0                │                      │   ▲ cni0                │
 │   ▼                     │  VXLAN, udp 8472     │   │                     │
 │ flannel.1 ──► tailscale0 ═══════ tailnet ═════► tailscale0 ──► flannel.1 │
 └─────────────────────────┘  (WireGuard inside)  └─────────────────────────┘
```

- Pod-to-pod traffic between nodes is VXLAN inside WireGuard. The servers can be on different networks, behind any NAT.
- The [[Firewall and nftables|firewall]] trusts exactly the interfaces this path uses.
- The tailnet policy allows `tag:server` → `tag:server` only on 6443 (API), 10250 (kubelet), 8472/udp (flannel), 9100 (node-exporter) and 3901 (Garage).

## Reaching the tailnet from a pod
A pod does not join the tailnet. It uses its node's:

1. The pod asks [[CoreDNS]] for `keycloak.<tailnet>`.
2. The ConfigMap `coredns-custom` forwards the zone `<tailnet>` to Tailscale's resolver, which the node's `tailscaled` answers.
3. The pod connects to the answer, a Tailscale address. The node routes it into `tailscale0`, and the packet leaves as `tag:server`.
4. The policy lets `tag:server` reach `tag:k8s-ingress:443`, so pods can use the sign-in discovery and run probes, and nothing more.

## Exposure: the Tailscale operator
The [[Tailscale Kubernetes operator]] runs two proxy groups on the control plane:

| Proxy group | Type | Tag | Serves |
|---|---|---|---|
| `ingress` | ingress | `tag:k8s-ingress` | every Ingress as a Tailscale Service `svc:<name>` with a certificate |
| `api` | kube-apiserver, auth mode | `tag:k8s-api` | the Kubernetes API as `homelab-api.<tailnet>`, with tailnet identity |

How an Ingress becomes an address, and why port 80 matters, is in [[Homelab gateway and sign-in]].

## Edge cases
- **CoreDNS lives on the control plane.** If the control plane is down, pods on the worker can't resolve Service names, and new connections fail.
- **A node's address is its Tailscale address.** If Tailscale is down on a node, the node is cut off from the cluster even when its LAN works.
- **The cluster's API is not on the LAN.** `kubectl` from the Mac goes through `homelab-api.<tailnet>`. On a server, `kubectl` works locally as root.

## Check yourself
1. A new chart's pod is `Pending` with "untolerated taint". What two things does it need to run on the control plane, and should it?
> [!success]- Answer
> A toleration of `node-role.kubernetes.io/control-plane:NoSchedule` *and* a node selector `node-role.kubernetes.io/control-plane: "true"`. The toleration only allows it there, and the selector sends it there. It should run there only if it delivers, holds secrets or observes. Anything else belongs on the worker, where it can go with neither setting.
2. Why can't a pod reach every tailnet device?
> [!success]- Answer
> Its traffic leaves as the node's identity, `tag:server`, and the policy grants `tag:server` only the cluster ports between servers and 443 on the ingress proxies. Every other destination is denied by the tailnet itself.
3. Why is flannel told to use `tailscale0` and not the LAN interface?
> [!success]- Answer
> The servers don't share a LAN they can rely on, and the LAN isn't trusted. With flannel on `tailscale0`, VXLAN packets travel inside WireGuard between authenticated nodes, and the firewall can drop everything that doesn't come over the tailnet.

## Go further
- [k3s: server configuration](https://docs.k3s.io/cli/server)
- [Tailscale Kubernetes operator](https://tailscale.com/kb/1236/kubernetes-operator)
- [CoreDNS: forward plugin](https://coredns.io/plugins/forward/)
