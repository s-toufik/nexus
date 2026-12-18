---
type: concept
domain: Kubernetes
level: intermediate
tags: [concept, kubernetes, networking]
updated: 2026-12-05
---

# hostPort and hostNetwork

> Two ways for a pod to use the node's own network. A **hostPort** maps one port of the node to the pod; **hostNetwork** puts the pod directly in the node's network namespace, seeing every interface.

## Why it matters
Services are reachable inside the cluster only. To let your devices in, something must listen on the machine's address. In big clusters that's a LoadBalancer or an Ingress controller; on one node, a hostPort bound to a chosen IP is the simplest, most explicit way.

## How it works
- `ports: [{ containerPort: 443, hostPort: 443, hostIP: 100.x.y.z }]`: the CNI forwards `100.x.y.z:443` on the node to the pod. Without `hostIP`, it binds **every** address of the node.
- Only one pod per node can hold a given `hostIP:hostPort` → the scheduler leaves a second one `Pending` (`didn't have free ports`).
- `hostNetwork: true`: the pod's processes listen on the node's interfaces directly; useful to observe the node's own network; dangerous because a `0.0.0.0` listener is on the LAN too.

## In our projects
- Every published port is a hostPort with `hostIP` = the Tailscale address (`global.hostIP`). The chart **refuses** to render a hostPort without it ([[kube-charts]]).
- Caddy publishes 443, 8443, 3000, 9090, …; MongoDB 27017; Kafka 9094; agent-runtime 8000; agent-toolbox 8001.
- **Alloy** uses `hostNetwork` (to see the server's network traffic). It names every address it listens on: its UI on the node address `<internal-ip>:12346`; OTLP 4317/4318 on the node address (for pods) and on the Tailscale address (for your laptop), read from `TAILNET_IP`.
- A NetworkPolicy can't select a hostNetwork pod: apps reach Alloy's OTLP through an `ipBlock` on `<internal-ip>/32` ([[NetworkPolicy]]).
- `make validate` checks no two releases want the same host port; `make verify` checks every listener is on the Tailscale address.

## Pitfalls we met
- hostPorts force `Recreate` updates on one node.
- A hostNetwork pod needs `dnsPolicy: ClusterFirstWithHostNet` to still resolve cluster names.
- `ss -tlnp` on the host doesn't show hostPorts at all: the CNI's portmap plugin implements them as NAT rules (`sudo iptables-save -t nat | grep CNI-HOSTPORT`), not listening sockets.

## Check yourself
1. What would happen if `hostIP` were left out for MongoDB's 27017?
> [!success]- Answer
> The hostPort would bind every address of the node, so MongoDB would also be published on the home network's address, not just the tailnet. That's why the chart refuses to render a hostPort without `hostIP`.
2. Why does Alloy need `hostNetwork`, and what did we do to keep it off the LAN?
> [!success]- Answer
> To see the server's own network interfaces and traffic, which only the host network namespace shows. To keep it off the LAN it listens only on the node address `<internal-ip>:12346`, not `0.0.0.0`.

## Go further
- [Configuration good practices](https://kubernetes.io/blog/2025/11/25/configuration-good-practices/) — including why to avoid hostPort when you can.
- [Linux network namespaces, explained](https://lwn.net/Articles/580893/).
