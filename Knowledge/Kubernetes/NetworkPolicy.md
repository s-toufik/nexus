---
type: concept
domain: Kubernetes
level: intermediate
tags: [concept, kubernetes, security, networking]
updated: 2026-12-18
---

# NetworkPolicy

> A firewall rule for pods, written as labels: "pods labelled X may receive traffic only from pods labelled Y, on port Z". Once a pod is selected by a policy for a direction, everything not allowed in that direction is denied.

## Why it matters
By default every pod can reach every other pod. If one is compromised, it can reach your database. NetworkPolicies let you shrink each pod's reach to what it needs — the network form of [[Least privilege and defence in depth|least privilege]].

## How it works
- `podSelector` picks the pods the policy protects; `policyTypes: [Ingress, Egress]`.
- `ingress.from` / `egress.to` list allowed peers: `podSelector`, `namespaceSelector`, `ipBlock` (CIDR with `except`), plus `ports`.
- **Additive**: several policies on one pod combine (union of what they allow). There's no "deny" rule — denial is the absence of an allow.
- **Egress needs DNS**: if you restrict egress, allow UDP/TCP 53 to `kube-dns` or nothing resolves.
- Enforced by the network plugin (k3s ships a policy controller with Flannel). A cluster without one ignores policies silently.

## In our projects
- The app chart renders one policy per app: ingress on its `http` port, only from the namespaces in `ingressFrom`, by default `tailscale` (the portal's proxy), `apps` (the other apps) and `monitoring` (Prometheus) ([[kube-charts]]).
- So a pod in `databases`, `kafka` or `llm` can't call an app, and an app that should only be called by its peers can narrow the list in its values.
- The policy is ingress only. What an app may *call* is bounded by what it has credentials for: its database role, its Kafka ACLs, the roles of its Keycloak client ([[Homelab security model]]).

## Pitfalls we met
- Traffic from the node itself (kubelet probes, host-network pods like node-exporter) arrives from the node's addresses, not from a namespace. Probes still work because the kubelet's traffic to its own pods is always allowed.
- A timeout (not "refused") is the signature of a NetworkPolicy drop.

## Check yourself
1. Write a policy that lets only pods labelled `app: web` reach `postgres` on 5432.
> [!success]- Answer
> ```yaml
> apiVersion: networking.k8s.io/v1
> kind: NetworkPolicy
> metadata: { name: postgres-from-web }
> spec:
>   podSelector: { matchLabels: { app: postgres } }
>   policyTypes: [Ingress]
>   ingress:
>     - from: [{ podSelector: { matchLabels: { app: web } } }]
>       ports: [{ protocol: TCP, port: 5432 }]
> ```
> Once `postgres` is selected for Ingress, everything else is denied.
2. Why does an egress policy without a DNS rule break *everything*?
> [!success]- Answer
> Every connection starts with a name lookup. With egress restricted and no rule to `kube-dns` on port 53, lookups time out, so nothing can be reached by name, even destinations the policy allows.
3. Why does the app chart allow namespaces rather than single pods?
> [!success]- Answer
> The callers of an app change: a new app in `apps`, a new proxy in `tailscale`. Namespaces are stable, named after what they hold, and their label `kubernetes.io/metadata.name` is set by Kubernetes itself, so a pod can't fake it. Single pods can still be named when one app must be fenced tighter.

## Go further
- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/).
- [NetworkPolicy editor and recipes](https://github.com/ahmetb/kubernetes-network-policy-recipes).
