---
type: concept
domain: Delivery
level: beginner
tags: [concept, delivery]
updated: 2026-12-18
---

# Ansible

> Ansible configures machines over SSH from a list of tasks: each task describes a state (this package installed, this file with this content, this service running) and changes the machine only when it isn't in that state yet.

## Why it matters
- **Servers become code.** Their setup is reviewed, versioned and repeatable, instead of living in someone's memory or a long guide.
- **Converging, not scripting.** Running a playbook twice is safe: the second run changes nothing on a server that is already right.

## How it works
- An **inventory** lists the hosts and their groups, with variables per host and per group (`group_vars/`).
- A **playbook** maps groups to **roles**. A role holds tasks, defaults, templates (Jinja2) and handlers.
- A **task** calls a **module** (`apt`, `template`, `systemd_service`, `command`…). The module reports `ok` (already right) or `changed`.
- A **handler** runs once at the end, or at `flush_handlers`, when a task that notifies it changed something: restart a service only if its config changed.
- **delegate_to** runs a task on another host, for example reading a token on the control plane while configuring a worker.

## In our projects
- [[Homelab servers]]: `make servers` runs the roles `base`, `firewall`, `power`, `tailscale`, `garage` and `k3s`, over [[Tailscale]] SSH, as root.
- `make openbao` uses Ansible against an API rather than a host: it configures OpenBao through its HTTP API.

## Pitfalls we met
- **Facts of the delegating host.** In a task delegated to another host, `inventory_hostname` is still the *delegating* host. We set each host's `ansible_host` explicitly, so delegated connections go where they should.
- **A play-level `connection: local` overrides delegation.** Tasks delegated to a server then ran on the Mac. The fix was to drop the play-level setting.
- **Defaults are per role.** A variable in one role's defaults isn't visible to another play. Shared values belong in `group_vars/all.yml`.

## Check yourself
1. Why is a `template` task better than `echo … > file` in a `shell` task?
> [!success]- Answer
> The template module compares the rendered content with the file and changes it only when they differ, reports `changed` correctly, and can notify a handler. A shell echo rewrites the file every time, always reports a change (or never), and can't tell a handler whether anything really changed.
2. A worker's task reads a file on the control plane with `delegate_to`. Whose variables does it see?
> [!success]- Answer
> The worker's: delegation moves where the task runs, not whose task it is. `inventory_hostname` and host variables still belong to the worker, which is why connection details for the delegate must come from the delegate's own inventory entry.

## Go further
- [Ansible documentation](https://docs.ansible.com/)
- [Ansible: delegation](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_delegation.html)
