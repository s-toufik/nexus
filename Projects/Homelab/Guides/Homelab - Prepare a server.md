---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Prepare a server

> Turn a fresh machine into something Ansible can configure.

**Where:** the new machine, then your Mac · **All guides:** [[Homelab guides]]

## 1. Install
1. Install Ubuntu Server 26.04 with your user. For a laptop, set the BIOS to power on when AC returns.

## 2. Join the tailnet
1. Install Tailscale:
   - `curl -fsSL https://tailscale.com/install.sh | sh`
2. Join with SSH and the server tag:
   - `sudo tailscale up --ssh --advertise-tags=tag:server`
3. Check from the Mac: `ssh root@<server>.<tailnet> hostname` → prints the server's name.

## If it goes wrong
- SSH is refused: the device lacks `tag:server`, or you aren't a tailnet admin. See the policy's `ssh` section.

## Why it works
- [[Homelab servers]] — what Ansible does next.
