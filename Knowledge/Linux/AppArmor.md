---
type: concept
domain: Linux
level: intermediate
tags: [concept, linux]
updated: 2026-12-18
---

# AppArmor

> AppArmor is a Linux security module that confines programs by profile: which files they may touch, which capabilities they may use, and which other processes they may signal or trace.

## Why it matters
- **Containers are processes.** Their isolation leans on kernel features, AppArmor among them on Ubuntu. Knowing it explains failures that look like application bugs.

## How it works
- A **profile** has a name (its **label**) and rules: file paths, capabilities, network, and `signal` and `ptrace` rules with a `peer=` label.
- Container runtimes apply a default profile to every container, for example `cri-containerd.apparmor.d` for containerd. Its signal rules allow signals between processes with the same label.
- **Stacking** confines a process by two profiles at once, written `A//&B`. Ubuntu's `kernel.apparmor_restrict_unprivileged_unconfined=1` turns an unprivileged change of profile into a stack, so container processes end up labelled `cri-containerd.apparmor.d//&unconfined`.
- Denials appear in the kernel log: `apparmor="DENIED" operation="signal" …`.

## In our projects
- [[Homelab servers]] and [[Homelab data]]: on Ubuntu 26.04, PostgreSQL could not stop its own processes. pg_ctl got "Permission denied" sending a signal inside its container, and the bootstrap crash-looped. containerd 2.3.8, shipped with k3s v1.37.4, adds `signal` and `ptrace` rules for the stacked peer.

## Pitfalls we met
- **containerd keeps a loaded profile.** It loads its default profile only if no profile of that name is in the kernel. After an upgrade, the old profile stays until a reboot.
- **It looks like an app bug.** The application reports a timeout or a permission error. Only `dmesg` shows the denial.

## Check yourself
1. Why did PostgreSQL fail while most other containers ran fine?
> [!success]- Answer
> PostgreSQL's tools signal the server process to stop, reload and checkpoint. Most containers never signal another process in the same container, so the missing `signal` rule for the stacked label never mattered to them.
2. Why isn't turning off `apparmor_restrict_unprivileged_unconfined` a good fix?
> [!success]- Answer
> It removes a host-wide protection against unprivileged processes escaping their confinement, to fix one runtime's profile. The right place for the fix is the profile itself, which is what the containerd update does.

## Go further
- [AppArmor documentation](https://apparmor.net/)
- [containerd: allow signals and ptrace for stacked profile peers](https://github.com/containerd/containerd/pull/14487)
