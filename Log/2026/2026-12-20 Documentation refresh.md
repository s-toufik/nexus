---
type: log
date: 2026-12-20
projects: ["[[Homelab]]", "[[Homelab UI]]", "[[Agent runtime]]", "[[Agent toolbox]]", "[[pycraftcore]]"]
tags: [log, homelab, documentation]
---

# 2026-12-20 Documentation refresh

## What we did
- **Every README matches the rebuilt homelab**: the apps (kitchen-atelier, tasker-service, notification-service, portal-service, agent-runtime, agent-toolbox, homelab-ui), the libraries and tooling (pycraftcore, kube-charts, ci-workflows, archetype) and homelab-infra's guides. Each has a *Using* and a *Working on* part; each repository's change sits on a local `docs/readme` branch.
- **One drawing for what a click does**: [[Homelab - What happens when you use the portal.excalidraw]], one lane per scenario (sign in, ask the assistant, run a Tasker workflow, find an ingredient and save a recipe, report an issue, open a platform UI), with the input, the work and the output of every hop. The tour of Homelab UI starts with it.
- **The nexus follows**: the project notes, decisions and repository notes (new: [[ci-workflows]], [[portal-service]]), the paths that still showed the old gateway, MongoDB or `users_tables`, and the tours of Homelab UI, the agent runtime, the agent toolbox and the homelab.
- **Leftovers of the old platform went to the Trash**: a stray copy of the overview drawing, the empty `tests/architecture/` folders the import-linter contracts replaced, the toolbox's SQLite sandbox of the removed `users_tables` tool, a stale pycraftcore `build/`.
- Checked: no link to a missing note, no real host name or tailnet in the vault.

## What I learned
- [[Transactional outbox]]: drawn hop by hop, a Tasker Notification card never calls Slack: it writes a row in `tasker.outbox` in the run's transaction, and the relay publishes it to Kafka for notification-service. A Slack outage delays the message, never the run.

## Next
- [ ] Push each repository's `docs/readme` branch and merge it.
- [ ] Screenshots of the Platform page once 2.4.0 runs ([[Homelab UI]]).
- [ ] agent-evaluation sends no token to the agents ([[Agent evaluation]]).
