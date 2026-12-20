---
type: architecture
project: "[[Homelab]]"
order: 1
tags: [homelab, architecture, linux]
updated: 2026-12-20
---

# Homelab servers

> Two Ubuntu machines that never sleep, configured entirely by Ansible from the Mac: a mini PC as the control plane and a laptop as the worker. Each one heals itself, reboots inside its own window, and keeps a copy of every backup.

Next: [[Homelab cluster and network]]

**Do it:** [[Homelab - Prepare a server]] · [[Homelab - Build the homelab from zero]] · [[Homelab - Keep the servers running]] · [[Homelab - Add a server]]

## Two machines, two jobs
| | Control plane | Worker |
|---|---|---|
| Hardware | mini PC | laptop |
| Inventory group | `control_plane` (exactly one host) | `workers` (one or more) |
| Power profile | `minipc`: never sleeps | `laptop`: never sleeps, ignores the lid, charges to 80 % if the firmware allows it |
| Nightly reboot window | 04:00 | 04:30 |
| Runs | the k3s server and etcd, delivery, secrets, observation | the k3s agent, data services, the apps |

They reboot half an hour apart, so the cluster never loses both at once. Both run Garage, so every backup exists on two disks.

## Nothing done by hand
[[Ansible]] runs from the Mac and reaches each server over [[Tailscale]] SSH as `root`. OpenSSH is off. The inventory `ansible/inventory/hosts.yml` is git-ignored: it holds the tailnet name and each host's `ansible_host`, `power_profile` and `garage_capacity`. `hosts.example.yml` shows its shape.

`make servers` runs `playbooks/servers.yml`, three plays in order:

```text
 play 1, every server   base ─► firewall ─► power ─► tailscale ─► garage
 play 2, control plane  k3s (server)
 play 3, workers        k3s (agent): wait for the join token, join, wait until Ready
```

| Role | What it guarantees |
|---|---|
| `base` | packages; UTC; unattended upgrades with a reboot inside the group's window; a 1 GB journal; kernel settings (`kernel.panic=10`, `panic_on_oops`, inotify limits); the software watchdog fed by [[systemd]]; no swap; the `internal0` interface |
| `firewall` | [[Firewall and nftables]]: accept from `lo`, `tailscale0`, `cni0`, `flannel.1` and Tailscale's UDP port; drop the rest |
| `power` | masks every sleep target; for a laptop, ignores the lid and caps the battery at 80 % through `charge_control_end_threshold`, when the firmware exposes it; otherwise the BIOS must do it |
| `tailscale` | Tailscale SSH and auto-update; `tailscaled` always restarts; a health check every 2 minutes that restarts it and reboots as a last resort; OpenSSH off; records the node's Tailscale address for the next roles |
| `garage` | Garage S3 as a systemd service; all nodes in one layout with replication factor 2; one bucket and one key per consumer |
| `k3s` | the k3s binary checked against its release checksum; its config, policies (Pod Security, audit, and the authentication configuration that lets the API server trust Keycloak ID tokens for Headlamp) and service; the node `Ready` before the play ends |

Each role is idempotent: running `make servers` again changes nothing on a server that is already right.

## Self-healing, layer by layer
```text
 a process hangs   ─► systemd restarts it (Restart=always)
 tailscaled hangs  ─► the health check restarts it; still down ─► reboot
 the kernel oopses ─► panic ─► reboot after 10 s
 everything freezes ─► the watchdog stops being fed ─► hardware-style reset
 a security update ─► unattended-upgrades installs it ─► reboot in the window
```

## Garage on the host
Garage is a small S3-compatible store ([[Object storage and Garage]]). It runs on the hosts, not in the cluster, for two reasons. etcd snapshots need S3 before the cluster exists, and a lost cluster must not take its backups with it.

| Bucket | Key | Written by |
|---|---|---|
| `etcd` | `k3s` | k3s, every 6 hours |
| `postgres` | `cnpg` | CloudNativePG, continuous WAL and a daily base backup |
| `openbao` | `openbao` | the daily OpenBao snapshot |

Each node has a dummy interface `internal0` with the same private address, `<internal-ip>`. Clients on a node call `<internal-ip>:3900` and always reach their own node's Garage. Garage replicates to the other node over the tailnet on port 3901.

## Edge cases
- **Delegated tasks need explicit addresses.** A task that one host delegates to another resolves `{{ inventory_hostname }}` as the delegating host. So each host names its own `ansible_host` in the inventory instead of computing it.
- **The worker can be faster than the control plane.** On a fresh install, the join token appears only once k3s has started. The worker waits for the file before it reads it.
- **A kernel update can need a newer k3s.** Ubuntu 26.04 stacks AppArmor profiles, and older containerd profiles then block signals inside a container ([[AppArmor]]). k3s v1.37.4 ships the fixed profile. containerd keeps a profile that is already loaded, so the new one takes effect only after a reboot.

## Check yourself
1. Why do the two groups reboot at different times?
> [!success]- Answer
> If both rebooted together, the cluster would be fully down for the reboot, and nothing would be left to watch or alert. Half an hour apart, one is always up: the control plane keeps alerts running while the worker reboots, and the worker keeps the apps running while the control plane comes back.
2. Why does Garage listen on a dummy interface with the same address on every node?
> [!success]- Answer
> The same configuration works on every node, and a client always writes to its local Garage without crossing the network. Replication to the other node then happens in Garage itself, on its own port.
3. A server is up but its Tailscale is stuck. What happens, and when?
> [!success]- Answer
> Within 2 minutes the health check notices `tailscaled` is not healthy and restarts it. If it still fails, the check reboots the server. Until then the node can't reach the cluster, because all node traffic goes over the tailnet.

## Go further
- [Ansible: playbooks](https://docs.ansible.com/ansible/latest/playbook_guide/index.html)
- [Garage documentation](https://garagehq.deuxfleurs.fr/documentation/)
- [Ubuntu: unattended upgrades](https://documentation.ubuntu.com/server/how-to/software/automatic-updates/)
