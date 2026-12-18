---
type: path
track: Platform
time: ~6 h
projects: ["[[Homelab]]"]
tags: [path]
updated: 2026-12-18
---

# Path - Linux, Git and the servers

> **Goal:** be at ease on the servers: know who runs what, who may read what, how services start and recover, and how a change travels through git to the cluster.
> **Time:** ~6 h over 2–3 sessions.
> **Before:** [[Path - Tour of the homelab]]. **Then:** [[Path - Networks you can reason about]] · [[Path - Python for services]]. **All paths:** [[Paths]]

## Principles → projects
| Principle | Where it lives in our projects |
|---|---|
| Users, groups, file permissions | `k3s.yaml` and `config.yaml` root-only (`0600`); pods run as non-root users |
| Secrets at a hidden prompt, never on the command line | `make user-add`, `make secret-set` |
| Services and timers that heal | k3s, tailscaled, the Tailscale health check, the software watchdog, unattended upgrades |
| Git as the source of truth | Ansible from the Mac; Argo CD deploys the newest release tag of homelab-infra |

How each lesson works: **Learn** (definitions, how it works, an example from our code, a common mistake) → **Do** (👀 only looks, ✋ changes something, with its undo) → **Check** (answer before opening) → **You can now**.

## 1. Processes, users and permissions · ~1.5 h

### Learn
**Definitions**
- **Process** — a running program, with a PID, an owner (user and groups), an environment, open files and limits.
- **User / group** — identities; a file belongs to one user and one group. `root` (UID 0) can do anything.
- **Permission bits** — `r` read, `w` write, `x` execute (for a folder: enter it), for **owner**, **group**, **others**. Written `rwxr-x---` or in octal `750` (r=4, w=2, x=1).
- **stdin / stdout / stderr** — the three standard streams; `|` connects one program's stdout to another's stdin.
- **Exit code** — a program's result: `0` success, anything else failure.

**How it works**
When a process opens a file, the kernel compares the process's user and groups with the file's owner, group and bits. Nobody logs in to the servers with a password: admins open a root shell with Tailscale SSH, and OpenSSH is off ([[Homelab servers]]).

**Example from our projects**
```text
-rw-------  root root  …  /etc/rancher/k3s/k3s.yaml
-rw-------  root root  …  /etc/rancher/k3s/config.yaml
```
1. `k3s.yaml` (the admin kubeconfig): only root reads and writes it (`rw-------` → `0600`), exactly `write-kubeconfig-mode: "0600"` in k3s' config.
2. `config.yaml` holds the join token and the backup key: the same `0600`, set by the Ansible task that writes it.
3. From your Mac, `kubectl` never reads either: the `homelab` context goes through the Tailscale operator's API proxy, which knows you by your tailnet identity.

**Common mistake** — a password as a command argument: `kcadm.sh … --password hunter2` is visible to every user in `ps` and saved in shell history. `make user-add` and `make secret-set` ask for each value at a hidden prompt instead.

### Do
1. 👀 From your Mac: `tailscale ssh root@<server>` → a root shell, no password asked.
2. 👀 `ls -l /etc/rancher/k3s/` → the two lines above.
3. 👀 `ps -eo user,pid,rss,comm --sort=-rss | head` → the biggest processes by memory (RSS in KiB); find `k3s` and `containerd`, and on the worker `llama-server`.
4. 👀 `ps -eo user,comm | grep -v root | head` → processes of containers run as other users (often numeric UIDs).

### Check
1. Why can you run `kubectl --context homelab` on your Mac, when `k3s.yaml` on the server is root-only?
> [!success]- Answer
> Your Mac doesn't use `k3s.yaml`. `make kubeconfig` points the `homelab` context at the Tailscale operator's API proxy, which authenticates you by your tailnet identity and lets tailnet admins act as cluster admins. `k3s.yaml` is only for root on the control plane.
2. Why is there no `sudo` in this lesson?
> [!success]- Answer
> Tailscale SSH logs admins in as `root` directly, and only admins: the tailnet policy decides who may open a shell. Nobody has a password-based account to elevate from.

**You can now:** read any permission line and say who can do what. Deep dive: [[Linux processes and permissions]].

## 2. Services that start and heal themselves · ~1.5 h

### Learn
**Definitions**
- **systemd** — Linux's service manager: starts the system and every service, restarts them, schedules timers, keeps the journal ([[systemd]]).
- **Unit** — something systemd manages: `.service` (a process), `.timer` (a schedule), `.target` (a state like `multi-user.target`).
- **enable / mask** — `enable` starts a unit at boot; `mask` makes it impossible to start at all.
- **Journal** — systemd's log store; `journalctl -u <unit>`; capped at 1 GB on our servers.
- **Watchdog** — a timer that resets the machine unless something keeps "feeding" it; here the kernel's `softdog`, fed by systemd.

**How it works**
At boot systemd reaches the default target (`multi-user.target`: no desktop), starting every enabled unit in dependency order (`Before=`, `After=`). A `Restart=always` service is restarted when it dies; a timer starts its service on a schedule. If systemd itself stops answering, it stops feeding the watchdog and the machine resets.

**Example from our projects** — the Tailscale health check (`ansible/roles/tailscale/templates`):
```ini
[Timer]
OnBootSec=5min
OnUnitActiveSec=2min

[Service]
Type=oneshot
ExecStart=/bin/sh -c 'state=$(tailscale status --json 2>/dev/null | jq -r .BackendState); [ "$state" = Running ] || systemctl restart tailscaled'
```
1. `OnBootSec=5min` — first run 5 minutes after boot (let the network come up).
2. `OnUnitActiveSec=2min` — then every 2 minutes after the last run.
3. The check restarts `tailscaled` when it runs but isn't connected. A `tailscaled` that dies is already restarted by its own `Restart=always`, 5 s later.

**Common mistake** — `systemctl disable` to stop a laptop sleeping: something else (the lid, idle) can still start the sleep target. The `power` role **masks** every sleep target.

### Do
1. 👀 `systemctl status k3s tailscaled garage nftables` → all `active`.
2. 👀 `systemctl list-timers` → `tailscale-watchdog`, `apt-daily-upgrade` and their next run.
3. 👀 `journalctl -u k3s --since "1 hour ago" | tail -20`; `journalctl --list-boots | tail -3` → any reboot you didn't expect, outside the 04:00 and 04:30 windows?

### Check
1. Tailscale gets stuck at 3 a.m. without crashing. What happens, and what is the node meanwhile?
> [!success]- Answer
> Within 2 minutes the health check sees a `BackendState` other than `Running` and restarts `tailscaled`. Meanwhile the node is cut off from the cluster: its node address and flannel both live on the tailnet.
2. The whole worker freezes. What brings it back?
> [!success]- Answer
> systemd stops feeding the software watchdog; after 30 s `softdog` resets the machine. A kernel oops does it sooner: `panic_on_oops` and `kernel.panic=10` reboot after 10 s.

**You can now:** find why a service isn't running, and what ran last night.

## 3. Git as the source of truth · ~1.5 h

### Learn
**Definitions**
- **Commit** — a snapshot of the files with a message and a parent; identified by a hash.
- **Branch** — a movable name pointing at a commit; **tag** — a fixed name for one commit (a release).
- **Remote** — another copy of the repository (GitHub); `push` sends, `pull` fetches and integrates.
- **revert vs reset** — `revert` adds a new commit undoing one (safe on shared branches); `reset` moves the branch (rewrites history).

**How it works**
```text
app repository: develop ──► main ──tag vX.Y.Z──► image + chart ──► pull request "deploy(<app>): X.Y.Z"
                                                                  in homelab-infra, merged by itself
homelab-infra:  develop ──pull request──► main ──release workflow──► tag vA.B.C ──► Argo CD syncs it
```
Nobody changes the cluster by hand: git history is the complete record of what changed, when and why ([[Homelab deployment]]).

**Example from our projects** — what an app's CI (the shared `ci-workflows`) does per event:
| Event | Publishes | Deployed? |
|---|---|---|
| pull request, push to develop or main | nothing (checks only) | no |
| tag `vX.Y.Z-snapshot.N` on develop | image and chart `X.Y.Z-snapshot.N` | only with `make deploy` |
| tag `vX.Y.Z` on main | signed image and chart `X.Y.Z` | yes: the deployment pull request, then homelab-infra's next tag |

**Common mistake** — moving a tag after publishing (`git tag -f`): the image and chart already published under that version stay cached, and the cluster keeps running them. Ship a new patch version instead.

### Do
1. 👀 In `homelab-infra` on your Mac: `git log --oneline -- gitops/releases | head` → when app versions changed.
2. 👀 In `agent-runtime`: `git tag --sort=-creatordate | head -3`; `git log --oneline main..develop | head` → what's not released yet.
3. 👀 `make status` (raw: `kubectl --context homelab -n argocd get applications -o custom-columns='NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status,REVISION:.status.sync.revision'`) → every application `Synced` at the same revision.
4. ✋ In a scratch folder: `git init`, two commits, `git revert HEAD`, `git log --oneline` → three commits. Undo: delete the folder.

### Check
1. Which branch or tag makes a new agent-runtime version reach the homelab?
> [!success]- Answer
> A tag `vX.Y.Z` on `main`. Its release asks homelab-infra to deploy it; the pull request `deploy(agent-runtime): X.Y.Z` merges itself, homelab-infra's release workflow tags a new release, and Argo CD follows that tag.

**You can now:** say for any change where it lives in history and how it reaches the cluster. Deep dives: [[Git]] · [[Git flow]] · [[GitOps and Argo CD]].

## 4. The servers' design, as a whole · ~1 h

### Learn
**Definitions**
- **Node IP** — the address Kubernetes knows a machine by; ours is each server's Tailscale address.
- **Dummy interface** — a virtual interface that is always up; ours, `internal0`, carries `<internal-ip>`, the same on every node.
- **Idempotent** — running it again changes nothing when things are already right: every [[Ansible]] role is.
- **Reboot window** — when unattended upgrades may reboot a server after a security update.

**How it works**
Two servers, two jobs: the control plane (a mini PC) delivers, keeps secrets and watches; the worker (a laptop) runs the data and the apps. Ansible prepares both from your Mac, over Tailscale SSH: `base`, `firewall`, `power`, `tailscale`, `garage`, then `k3s`. Both reach each other only over the tailnet, so they can sit on any network. Each keeps a local Garage on `internal0` for backups, and they reboot half an hour apart, so one is always up.

**Example from our projects** — the reboot window is `base_reboot_time: "04:00"` in `ansible/inventory/group_vars/control_plane.yml` and `"04:30"` in `workers.yml`; the unattended-upgrades setting it fills (`ansible/roles/base/templates/52homelab-upgrades.j2`, excerpt):
```text
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "{{ base_reboot_time }}";
```
A server reboots only when an update needs it, and only in its window.

**Common mistake** — fixing a server by hand. The next `make servers` puts back what the roles say; change the role instead, then run it.

### Do
1. 👀 `ip -4 addr show internal0` → `inet <internal-ip>/32`.
2. 👀 `nft list table inet homelab` → `policy drop` and the trusted interfaces ([[Path - Networks you can reason about]]).
3. 👀 On your Mac: `make servers LIMIT=<server>` (raw: `cd ansible && uv run ansible-playbook playbooks/servers.yml --limit <server>`) → `changed=0` on a server that is already right.
4. On paper: the two servers, Tailscale between them, k3s on top, Garage on each.

### Check
1. Why do the servers reboot half an hour apart?
> [!success]- Answer
> If both rebooted together, the whole homelab would be down, with nothing left to watch or alert. Apart, the control plane keeps alerting while the worker reboots, and the worker keeps the apps running while the control plane comes back.
2. Why is the node IP the Tailscale address and not the LAN address?
> [!success]- Answer
> The servers don't share a network they can rely on, and the LAN isn't trusted. The Tailscale address is stable wherever a server is plugged in, and every node-to-node packet then travels encrypted.

**Milestone:** you can explain how the servers boot, heal themselves and stay private — to someone who has never seen them. Deep dive: [[Homelab servers]].
