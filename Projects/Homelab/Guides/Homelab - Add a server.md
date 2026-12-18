---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Add a server

> Add another worker to the cluster.

**Where:** the new machine, then your Mac · **All guides:** [[Homelab guides]]

## 1. Prepare and declare it
1. Prepare it ([[Homelab - Prepare a server]]).
2. Add it under `workers:` in `ansible/inventory/hosts.yml`, with `ansible_host`, `power_profile` and `garage_capacity`.

## 2. Configure every server
1. Run:
   - `make servers`
   - raw: `cd ansible && uv run ansible-playbook playbooks/servers.yml`
2. Check: `kubectl --context homelab get nodes` → the new node `Ready`.

## If it goes wrong
- It doesn't join: the control plane must be `Ready`, and the policy must give the new device `tag:server`.

## Why it works
- [[Homelab servers]] — the plays and Garage's layout.
