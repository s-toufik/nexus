---
type: concept
domain: Networking
level: beginner
tags: [concept, networking, security]
updated: 2026-12-18
---

# Tailscale

> A private network ("tailnet") between your devices, wherever they are, built on WireGuard: each device gets a stable `100.x.y.z` address and a name, connections are encrypted end to end, and nothing needs to be open on your router.

## Why it matters
Reaching a home server from outside usually means port forwarding — exposing it to the whole internet. Tailscale flips that: only your authenticated devices can reach it at all. It's the zero-trust idea ("the network isn't trusted, identity is") made simple.

## How it works
- **WireGuard** tunnels between every pair of devices (a mesh), with keys distributed by Tailscale's coordination server; traffic goes directly peer to peer, or through a relay (DERP) if NAT blocks it.
- **Addresses** from `100.64.0.0/10` (carrier-grade NAT range, never on the public internet) ([[IP addresses and CIDR]]).
- **MagicDNS**: a name `<name>.<tailnet>` for every device and Service.
- **HTTPS certificates** for those names, issued through Tailscale.
- **Tags** name machines by role instead of by owner; **grants** (the policy) say which identities and tags may reach which tags on which ports.
- **Tailscale SSH**: the tailnet authenticates SSH sessions, so no SSH keys or OpenSSH are needed.
- **Services**: a name with its own address and certificate, served by one or more hosts.

## In our projects
- **The only way in.** Both servers join the tailnet as `tag:server`; nothing listens on the LAN ([[Homelab servers]], [[Firewall and nftables]]).
- **The cluster rides it.** Each node's Kubernetes address is its Tailscale address, and flannel's VXLAN runs over `tailscale0`, so the two servers can sit on any networks ([[Homelab cluster and network]]).
- **Every address people use is a Tailscale Service**, created by the [[Tailscale Kubernetes operator]] from an Ingress: `homelab`, `argocd`, `grafana`, `keycloak`, `bao`, each with its own certificate.
- **The policy is code**: `tailscale/policy.hujson` in homelab-infra, tested on every pull request to `main` and applied by the release workflow. Members reach the ingress proxies on 443 and 80; admins reach the API proxy and the servers' SSH; servers reach each other only on the cluster's ports.
- **Self-healing:** `tailscaled` restarts on failure, and a timer checks it every 2 minutes, restarting it and rebooting as a last resort.

## Pitfalls we met
- Without MagicDNS and HTTPS enabled in the admin console, no Service gets a certificate.
- A node whose Tailscale is down is cut off from the cluster, even with a working LAN: every node address is on the tailnet.

## Check yourself
1. Why is `100.64.0.0/10` a safe range for a private overlay network?
> [!success]- Answer
> It's reserved for carrier-grade NAT and never routed on the public internet, and home networks rarely use it, so it won't clash with your LAN's `192.168.x.x` or a company's `10.x.x.x`.
2. What does Tailscale replace that a classic home-server setup would need?
> [!success]- Answer
> Port forwarding on the router (a server exposed to the whole internet), a dynamic DNS name, a public certificate setup, and a VPN between the servers. Only your signed-in devices can reach anything at all.

## Go further
- [How Tailscale works](https://tailscale.com/blog/how-tailscale-works).
- [MagicDNS](https://tailscale.com/docs/features/magicdns), [HTTPS certificates](https://tailscale.com/docs/how-to/set-up-https-certificates), [grants](https://tailscale.com/kb/1324/grants), [Tailscale SSH](https://tailscale.com/kb/1193/tailscale-ssh).
- [WireGuard](https://www.wireguard.com/).
