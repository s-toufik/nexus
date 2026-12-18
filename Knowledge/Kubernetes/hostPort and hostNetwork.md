---
type: concept
domain: Kubernetes
level: intermediate
tags: [concept, kubernetes, networking]
updated: 2026-12-18
---

# hostPort and hostNetwork

> Two ways for a pod to use the node's own network. A **hostPort** maps one port of the node to the pod; **hostNetwork** puts the pod directly in the node's network namespace, seeing every interface.

## Why it matters
Services are reachable inside the cluster only. Something that must be reached *at the node's address*, or must see the node's own network, needs one of these. They are also a classic way to expose more than you meant to, so knowing when not to use them matters as much.

## How it works
- `ports: [{ containerPort: 9100, hostPort: 9100, hostIP: <address> }]`: the CNI forwards `<address>:9100` on the node to the pod. Without `hostIP`, it binds **every** address of the node.
- Only one pod per node can hold a given `hostIP:hostPort` → the scheduler leaves a second one `Pending` (`didn't have free ports`).
- `hostNetwork: true`: no pod network at all. The process listens on the node's interfaces as if it ran on the host, sees its traffic, and its ports are the node's ports.
- Both are refused by Pod Security `baseline` and `restricted`: only a namespace allowed `privileged` can run them.
- The alternatives keep pods on the pod network: a `LoadBalancer` Service, or an Ingress served by a controller.

## In our projects
- **Nothing the apps serve uses them.** People reach the homelab through Ingresses that the [[Tailscale Kubernetes operator]] turns into tailnet addresses, and pods reach each other through Services ([[Homelab cluster and network]]).
- **node-exporter** runs with `hostNetwork` (and the host's PID namespace), because its job is to report the node itself: CPU, memory, disks, network interfaces. It listens on 9100 on the node's address, which is its Tailscale address. Prometheus, on the control plane, scrapes the worker's node-exporter there, which is why the tailnet policy allows `tag:server` → `tag:server` on 9100 ([[Homelab observability]]).
- It runs in `monitoring`, one of the three namespaces whose Pod Security level is `privileged` ([[Homelab security model]]).

## Pitfalls we met
- `ss -tlnp` on the host shows a `hostNetwork` listener, because it's a real socket on the host. It doesn't show `hostPort`s at all: the CNI's portmap plugin implements them as NAT rules (`iptables-save -t nat | grep CNI-HOSTPORT`), not listening sockets.
- A host-network pod's traffic comes from the node's address, not from a pod or namespace: a NetworkPolicy's `podSelector` or `namespaceSelector` never matches it.

## Check yourself
1. Why does node-exporter use `hostNetwork` rather than a hostPort?
> [!success]- Answer
> It must *see* the node's network: its interfaces and their counters exist only in the host's network namespace. A hostPort would only forward a port to a pod that still lives on the pod network, where it would report its own virtual interface.
2. node-exporter listens on 9100 on every interface of the node. What keeps the home network from reading it?
> [!success]- Answer
> The server's firewall: nftables accepts traffic only from `lo`, `tailscale0` and the cluster's interfaces, and drops the rest, so a LAN device never reaches 9100. On the tailnet, the policy allows 9100 only between servers ([[Firewall and nftables]]).
3. Why is publishing an app with a hostPort a worse idea than an Ingress here?
> [!success]- Answer
> It ties the app to one node and one port, forces `Recreate` updates, needs a `privileged` namespace, and exposes it on whatever address the port binds, outside the tailnet's identities and certificates. An Ingress on the Tailscale operator gives it a name, a certificate and the policy's access rules, with the pod staying on the pod network.

## Go further
- [Configuration good practices](https://kubernetes.io/blog/2025/11/25/configuration-good-practices/) — including why to avoid hostPort when you can.
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/).
