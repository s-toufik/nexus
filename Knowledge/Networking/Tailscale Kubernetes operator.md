---
type: concept
domain: Networking
level: intermediate
tags: [concept, networking]
updated: 2026-12-18
---

# Tailscale Kubernetes operator

> An operator that connects a Kubernetes cluster to a tailnet: it turns Ingresses and Services into tailnet devices or Tailscale Services, and can expose the Kubernetes API with tailnet identity.

## Why it matters
- **Private by default.** A service reachable only by tailnet members needs no public IP, no load balancer and no public certificate.
- **Identity at the network layer.** The tailnet policy decides who can connect before any application code runs.

## How it works
- The operator signs in with an **OAuth client** and creates proxy devices tagged as the policy allows.
- A **ProxyGroup** is a set of proxy pods shared by many Ingresses (type `ingress`) or one API server proxy (type `kube-apiserver`). A **ProxyClass** sets their pod settings, such as the node they run on.
- An Ingress with class `tailscale` becomes a **Tailscale Service** `svc:<name>`, served by the group's proxies at `<name>.<tailnet>` with a Let's Encrypt certificate obtained through Tailscale.
- A Service must be **approved** before its name works: by hand, or automatically by the policy's `autoApprovers.services` for the advertising device's tag.
- The API server proxy in **auth mode** maps the caller's tailnet identity to Kubernetes users and groups, through grants with `tailscale.com/cap/kubernetes`.

## In our projects
- [[Homelab cluster and network]] and [[Homelab gateway and sign-in]]: two proxy groups on the control plane. `ingress` (`tag:k8s-ingress`) serves every Ingress, and `api` (`tag:k8s-api`) serves `homelab-api.<tailnet>`, where tailnet admins act as `system:masters`.
- Every Ingress uses the shared `lib.ingress` template: proxy group, tag and HTTP redirect.

## Pitfalls we met
- **HTTPS-only Services can deadlock.** The proxy advertises only after it has a certificate, the certificate needs approval, and approval comes with the advertisement. HTTP redirect mode advertises at once.
- **Hosts must be full names.** A rule host that isn't `<name>.<tailnet>` is ignored.
- **Clean up through Kubernetes.** Delete the Ingresses and ProxyGroups before wiping a cluster, so the operator removes its devices and Services.

## Check yourself
1. Why can a tag own other tags in the policy (`tag:k8s-ingress` owned by `tag:k8s-operator`)?
> [!success]- Answer
> The operator, as `tag:k8s-operator`, must create proxy devices with `tag:k8s-ingress` and `tag:k8s-api`. Tag ownership lets it apply exactly those tags and no others, without giving it a human's rights.
2. What's the difference between a tailnet device per Ingress and a Tailscale Service on a proxy group?
> [!success]- Answer
> A device per Ingress means one proxy pod and one device for each name. A proxy group serves many names from a few pods: each name is a Service that the group advertises, with its own certificate and approval. That makes fewer pods and devices, and a name can move between proxies.

## Go further
- [Tailscale Kubernetes operator](https://tailscale.com/kb/1236/kubernetes-operator)
- [Tailscale Services](https://tailscale.com/kb/1552/tailscale-services)
