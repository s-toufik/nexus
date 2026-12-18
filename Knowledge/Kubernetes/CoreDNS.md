---
type: concept
domain: Kubernetes
level: intermediate
tags: [concept, kubernetes, networking, dns]
updated: 2026-12-18
---

# CoreDNS

> The cluster's DNS server: it answers names like `keycloak.homelab.svc.cluster.local` with Service IPs, and forwards every other name to an upstream resolver.

## Why it matters
Every connection between services starts with a DNS lookup. When DNS is wrong, everything fails in confusing ways — timeouts, wrong certificates, sign-in loops. Knowing who answers what is half of network debugging ([[DNS]]).

## How it works
- Each pod's `/etc/resolv.conf` points to CoreDNS' Service, with **search domains** (`identity.svc.cluster.local`, `svc.cluster.local`, …) so `keycloak` expands to the full name.
- CoreDNS answers cluster names itself (the `kubernetes` plugin) and `forward`s the rest to the upstream servers it read from the node's resolv.conf (or the file k3s' `resolv-conf` names).
- Config is a Corefile; [[k3s]] lets you add server blocks / rewrites through the `coredns-custom` ConfigMap in `kube-system`.

## In our projects
- **The tailnet's zone:** the `tailscale-config` chart writes `coredns-custom` with a server block for `<tailnet>` that forwards to Tailscale's resolver. The node's `tailscaled` answers it, so a pod resolves `keycloak.<tailnet>` to a Tailscale address and reaches it through its node ([[Homelab cluster and network]]).
- That's how Grafana, Argo CD and OpenBao discover Keycloak at the same public name as browsers, with a certificate that matches ([[Homelab gateway and sign-in]]).
- **Placement:** CoreDNS runs on the control plane. When the control plane is down, pods on the worker can't resolve names, and new connections fail.

## Pitfalls we met
- **A forward that isn't synced.** If the `tailscale-config` Application isn't synced, the server block is missing and pods can't resolve tailnet names: sign-in discovery and the blackbox probes fail first.
- `ndots:5` in pods: names with fewer than 5 dots are tried with every search domain first — external lookups do several queries. Write a trailing dot, or the full name, when it matters.

## Check yourself
1. Trace what happens when Grafana's pod resolves `keycloak.<tailnet>`.
> [!success]- Answer
> It asks CoreDNS, after trying the search domains. The `<tailnet>` server block forwards the question to Tailscale's resolver, which the node's `tailscaled` answers with the address of the `ingress` proxy group. Grafana connects to it; the node routes the packet into `tailscale0`, it leaves as `tag:server`, and the policy lets `tag:server` reach `tag:k8s-ingress` on 443. The proxy presents the certificate for `keycloak.<tailnet>` and passes the request to Keycloak.
2. Why not let the pod join the tailnet itself?
> [!success]- Answer
> Every pod would need its own Tailscale identity, key and sidecar, and the policy would have to know them all. Using the node's Tailscale keeps one identity per server, `tag:server`, with a small, fixed set of grants.

## Go further
- [Customizing DNS service](https://kubernetes.io/docs/tasks/administer-cluster/dns-custom-nameservers/).
- [CoreDNS manual](https://coredns.io/manual/toc/) and the [rewrite plugin](https://coredns.io/plugins/rewrite/).
- [Debugging DNS resolution](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/).
