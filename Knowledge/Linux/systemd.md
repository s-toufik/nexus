---
type: concept
domain: Linux
level: beginner
tags: [concept, linux]
updated: 2026-12-18
---

# systemd

> Linux's service manager: it starts the system, runs services as **units**, restarts them when they fail, schedules **timers**, and collects their logs in the **journal**.

## Why it matters
Everything on a server that isn't a pod — k3s itself, Tailscale, Garage, the firewall, the Tailscale health check — is a systemd unit. Knowing units, targets and timers is knowing how a server boots and heals.

## How it works
- **Units** in `/etc/systemd/system/`: `.service` (a process), `.timer` (a schedule that starts a service), `.target` (a group/state, like `multi-user.target`).
- `systemctl status|start|stop|restart|enable|disable|mask <unit>`; `mask` makes a unit impossible to start (used for sleep).
- `systemctl daemon-reload` after editing unit files.
- **Drop-ins**: `/etc/systemd/<thing>.conf.d/*.conf` override parts of a config without editing the original (logind, the watchdog).
- **Timers**: `OnCalendar=`, `OnBootSec=`, `OnUnitActiveSec=` — cron with logs and dependencies.
- **Journal**: `journalctl -u k3s -f`, `journalctl -b -1` (the previous boot — needs persistent journal).
- **Watchdog**: `RuntimeWatchdogSec=30s` — systemd pings the hardware watchdog; if systemd freezes, the hardware reboots the machine.

## In our projects
Ansible's roles set them up on both servers ([[Homelab servers]]):
- sleep targets masked; on the laptop, a logind drop-in ignores the lid;
- services: `k3s` (or `k3s-agent` on the worker), `tailscaled` (restarts on failure), `garage`, `nftables`;
- `tailscale-watchdog.timer`: every 2 minutes, 5 minutes after boot, it checks `tailscaled`, restarts it, and reboots as a last resort;
- a drop-in in `system.conf.d` sets `RuntimeWatchdogSec=30s`, so systemd feeds the software watchdog and a frozen machine resets itself;
- a journald drop-in caps the journal at 1 GB, and the journal is kept across boots to read what happened before a reboot.

## Pitfalls we met
- A unit change needs `systemctl daemon-reload`; Ansible's handlers do it, and restart only what changed.

## Check yourself
1. What's the difference between `disable` and `mask`?
> [!success]- Answer
> `disable` only removes the unit from boot: it can still be started by hand or by another unit. `mask` links it to `/dev/null`, so nothing can start it at all; that's why the sleep targets are masked.
2. How would you see why a server rebooted last night?
> [!success]- Answer
> `journalctl -b -1` shows the previous boot's journal (kept, since it's persistent): read its last lines (`-e`) for the cause, such as a watchdog, an out-of-memory or a power loss. `last -x reboot` lists reboot times.

## Go further
- [systemd.service](https://www.freedesktop.org/software/systemd/man/latest/systemd.service.html), [systemd.timer](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html), [journalctl](https://www.freedesktop.org/software/systemd/man/latest/journalctl.html).
- [Arch wiki: systemd](https://wiki.archlinux.org/title/Systemd) — the best practical reference.
