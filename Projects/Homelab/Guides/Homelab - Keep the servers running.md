---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Keep the servers running

> Upgrade k3s, and keep an eye on what keeps the servers healthy on their own.

**Where:** your Mac · **All guides:** [[Homelab guides]]

## 1. Upgrade k3s
1. Set `k3s_version` in `ansible/inventory/group_vars/all.yml`.
2. Upgrade the control plane, then the workers:
   - `make servers`
   - raw: `cd ansible && uv run ansible-playbook playbooks/servers.yml`
3. Reboot the worker, so containerd loads its new AppArmor profile: `ssh root@<worker>.<tailnet> systemctl reboot`
4. Once it is `Ready`, reboot the control plane: `ssh root@<control-plane>.<tailnet> systemctl reboot`
5. Check: `kubectl --context homelab get nodes -o wide` → every node on the new version.
6. Release the change ([[Homelab - Deploy a change]]).

## 2. Check the self-healing
1. Watchdog and health check: `ssh root@<server>.<tailnet> systemctl is-active tailscale-watchdog.timer` → `active`.
2. Last reboot: `ssh root@<server>.<tailnet> uptime -s` → inside the group's window when an update needed it.
3. Battery limit on a laptop: `ssh root@<worker>.<tailnet> 'cat /sys/class/power_supply/BAT*/charge_control_end_threshold'` → `80`. No such file: the firmware has no limit to set, so set it in the BIOS if it offers one.

## If it goes wrong
- A node stays `NotReady` after an upgrade: `ssh root@<server>.<tailnet> journalctl -u k3s -n 100`.

## Why it works
- [[Homelab servers]].
