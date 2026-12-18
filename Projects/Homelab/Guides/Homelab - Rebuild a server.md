---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Rebuild a server

> Start a worker again from a clean k3s state.

**Where:** your Mac · **All guides:** [[Homelab guides]]

## 1. Take it out
1. Drain it: `kubectl --context homelab drain <worker> --ignore-daemonsets --delete-emptydir-data`
2. Remove it: `kubectl --context homelab delete node <worker>`

## 2. Wipe the cluster state
1. Stop k3s and reboot: `ssh root@<worker>.<tailnet> 'systemctl disable --now k3s && systemctl reboot'`
2. Remove the state: `ssh root@<worker>.<tailnet> 'rm -rf /var/lib/rancher/k3s /etc/rancher/k3s /var/lib/kubelet /var/lib/cni /run/flannel /run/k3s'`

## 3. Bring it back
1. Configure it:
   - `make servers LIMIT=<worker>`
   - raw: `cd ansible && uv run ansible-playbook playbooks/servers.yml --limit <worker>`
2. Check: `kubectl --context homelab get nodes` → `Ready`.

A rebuilt control plane is a new cluster: [[Homelab - Reset the homelab]].

## If it goes wrong
- [[Homelab - Troubleshooting]].

## Why it works
- [[Homelab servers]].
