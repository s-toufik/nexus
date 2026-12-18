---
type: concept
domain: Networking
level: beginner
tags: [concept, networking, dns]
updated: 2026-12-18
---

# DNS

> The internet's phone book: it turns names (`grafana.example.com`) into addresses (`100.101.102.103`). A **resolver** asks on your behalf, following delegations from the root down to the server **authoritative** for the name.

## Why it matters
Every connection begins with a lookup, and *who answers* can differ by where you ask from — your Mac, a pod, a server. Many "it works here but not there" bugs are DNS answering differently in two places.

## How it works
- **Records**: `A` (IPv4), `AAAA` (IPv6), `CNAME` (alias), `TXT`, `MX`, `SRV`…
- **Resolution**: client → its configured resolver (`/etc/resolv.conf`) → root → `.net` → `example.net` → the authoritative answer, **cached** for its **TTL**.
- **Search domains** expand short names (`keycloak` → `keycloak.identity.svc.cluster.local`).
- **Split-horizon DNS**: the same name gets different answers inside and outside a network — on purpose.
- Tools: `dig +short name`, `nslookup`, `resolvectl query name`.

## In our projects
Three DNS worlds meet:
| Where | Who answers |
|---|---|
| Your devices, the servers | Tailscale's **MagicDNS**: `<name>.<tailnet>` → a Tailscale address ([[Tailscale]]) |
| Pods, for cluster names | [[CoreDNS]]: `postgres-rw.databases.svc` → a Service IP |
| Pods, for `<tailnet>` names | CoreDNS forwards the zone to Tailscale's resolver, which the node's `tailscaled` answers |

- Every address people use is `https://<name>.<tailnet>`: one Tailscale Service per name, with its own certificate ([[Homelab gateway and sign-in]]).
- An Ingress host must be the full name `<name>.<tailnet>`: the operator ignores a short one.

## Pitfalls we met
- Linux uses at most 3 `nameserver` lines; more → Kubernetes' `DNSConfigForming` warning.
- Caches: after a change, old answers live until their TTL ends.

## Check yourself
1. A pod and your Mac both resolve `grafana.<tailnet>`. Do they get the same answer, and how does the pod get it?
> [!success]- Answer
> The same Tailscale address. The Mac asks MagicDNS directly. The pod asks CoreDNS, which forwards the `<tailnet>` zone to Tailscale's resolver, answered by its node's `tailscaled`. The pod then connects through its node's Tailscale, as `tag:server`.
2. What's a TTL, and why does it matter when you move a service?
> [!success]- Answer
> Time to live: how long a resolver may cache an answer. When you move a service to a new address, clients keep the old one until their cached copy expires, so lower the TTL before a move.

## Go further
- [How DNS works (comic)](https://howdns.works/).
- [Cloudflare: what is DNS?](https://www.cloudflare.com/learning/dns/what-is-dns/)
- [Julia Evans: DNS zine](https://wizardzines.com/zines/dns/).
