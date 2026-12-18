---
type: concept
domain: Networking
level: intermediate
tags: [concept, networking, security, linux]
updated: 2026-12-18
---

# Firewall and nftables

> A firewall decides, packet by packet, what may enter, leave or cross a machine. **nftables** is Linux's current firewall framework: **tables** of **chains** hooked into the kernel's packet path, each a list of **rules** that match and act (`accept`, `drop`).

## Why it matters
Listening on an address doesn't mean you want everyone on that network to connect. A host firewall is the last line when a service binds more widely than intended — and Kubernetes and Tailscale write firewall rules themselves, so you must add yours without breaking theirs.

## How it works
- **Table** (`inet` = IPv4 + IPv6) → **chain** with `type filter hook input priority …; policy accept;` → rules.
- Rules match interfaces (`iifname`), ports (`tcp dport { 6443, 10250 }`), addresses (`ip daddr`), then act.
- **Priority** orders chains on the same hook; lower runs first.
- `nft list ruleset` shows everything (k3s' and Tailscale's tables too). iptables commands are translated into nftables on modern systems.

## In our projects
Ansible's `firewall` role writes `/etc/nftables.conf` and enables Ubuntu's `nftables` service on both servers ([[Homelab servers]]):
- one table, `inet homelab`, with an `input` chain at priority `filter - 10` and **policy drop**;
- accept established and related traffic; accept anything from `lo`, `tailscale0`, `cni0` and `flannel.1`;
- accept Tailscale's UDP port (41641), DHCP replies, and the ICMP messages a network needs;
- drop the rest: the LAN reaches nothing on the servers, not even SSH (OpenSSH is off; admins use Tailscale SSH).

The file starts with `table inet homelab` then `delete table inet homelab`, so loading it replaces only *our* table.

## Pitfalls we met
- **No `flush ruleset`.** Ubuntu's default `/etc/nftables.conf` flushes every table, including k3s' and Tailscale's. Ours replaces only its own table, so restarting the service is safe.
- Flannel's VXLAN arrives on `tailscale0` and leaves on `flannel.1`: both must be trusted, or pods on different nodes can't talk.

## Check yourself
1. Why accept by interface and drop everything else, rather than drop the LAN by address?
> [!success]- Answer
> The trusted paths are few and known: loopback, Tailscale and the cluster's own interfaces. Everything else is untrusted, whatever network the server is plugged into. Accepting by interface with a default drop works on any LAN, Ethernet or Wi-Fi, without naming it, and a new service is unreachable from the LAN until you decide otherwise.
2. Why does reloading our file not touch k3s' rules?
> [!success]- Answer
> Our rules live in their own table, and the file starts by declaring then deleting that table only. k3s' and Tailscale's rules are in their own tables, which reloading never touches.

## Go further
- [nftables wiki](https://wiki.nftables.org/wiki-nftables/index.php/Main_Page), [quick reference](https://wiki.nftables.org/wiki-nftables/index.php/Quick_reference-nftables_in_10_minutes).
- [Arch wiki: nftables](https://wiki.archlinux.org/title/Nftables).
