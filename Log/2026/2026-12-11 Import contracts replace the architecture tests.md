---
type: log
date: 2026-12-11
projects: ["[[Agent runtime]]", "[[Agent toolbox]]", "[[Tasker]]", "[[Notification service]]", "[[Kitchen Atelier]]", "[[Web framework benchmark]]", "[[Agent evaluation]]", "[[pycraftcore]]", "[[Archetype]]"]
tags: [log, architecture, testing, release]
---

# 2026-12-11 Import contracts replace the architecture tests

## What we did
- **Import contracts.** Every Python project now keeps its import rules as import-linter contracts in `.importlinter`, a file at each project's root, instead of a hand-written `tests/architecture/test_boundaries.py` that parsed imports with `ast` ([[Architecture tests]]).
  - The same rules, one contract each: `layers` (adapter > application > domain), `forbidden` (frameworks out of the domain and the application, the composition root out of the hexagon), `independence` (inbound adapters).
  - Shown in [[Python projects - Import contracts with import-linter.excalidraw|the drawing]], in Archetype's `Excalidraw/`.
- **pycraftcore as a root package.** An installed package is one node for import-linter. Listing pycraftcore in `root_packages` keeps its modules apart, so a domain may use `pycraftcore.dag` and still be refused `pycraftcore.outbox`.
- **pycraftcore's own contracts:** ports and schemas never import adapters; configuration models stay plain dataclasses (this replaces the AST test that kept pydantic out of them).
- **Where they run:** `make imports` (`uv run lint-imports .importlinter`), part of `make check`; a `lint-imports .importlinter` pre-commit hook; a "Check the import contracts" step in each GitHub CI lint job.
- **Every contract held on the first run**, and each one broke when a forbidden import was added on purpose.
  - [[Kitchen Atelier]] and [[Web framework benchmark]] read their application name and version with `from src import …`, so the "nothing imports `src`" rule only applies where it already was one.
  - Kitchen Atelier has no inbound adapters, so it has no inbound/outbound contract.
- **Releases prepared:** the feature branches are merged into `develop`, `develop` into `main`.
  - Tagged: pycraftcore `v8.0.0`, homelab-ui `v2.12.0`.
  - Kitchen Atelier, Agent toolbox and the benchmark changed only their checks: merged to `main`, no new version.
- **tasker-service 1.0.1.** Saving a workflow answered 500: the domain's `WorkflowState` was `active`, the table's check accepts only `ACTIVE`, `PAUSED`, `ARCHIVED` (as homelab-ui and the API docs spell it). The enum is upper case now; a row test and a router test pin the spelling. The fakes behind the tests enforce no table constraint, so only the real database showed it.
- **Decision:** contracts over hand-written AST tests.
  - Why: one tool instead of a walker re-implemented per project; contracts read as the rules themselves, see relative imports and can follow indirect chains.
  - Rejected: keeping the pytest files.
  - Where: a root `.importlinter` file (INI, passed to `lint-imports` by `make imports`, the pre-commit hook and CI), not `pyproject.toml`, so the build file stays about the build.

## Next
Replaces the Next list of [[2026-12-11 Tasker becomes one service, notifications on Slack]].
- [x] pycraftcore `v8.0.0` on PyPI; its CI `extras` matrix now covers every extra, and skips `runtime.adapter.remote` (the `runtime-remote` extra's) for `runtime` and `runtime-sandbox`.
- [x] tasker-service, notification-service and agent-runtime locked on PyPI's pycraftcore 8.0.0 (no local `uv` source).
- [x] Pushed `develop` and `main` everywhere; tags `v2.12.0` (homelab-ui), `v2.4.7` (agent-runtime), `v1.0.0` (tasker-service), `v0.2.0` (notification-service). Kitchen Atelier, Agent toolbox and the benchmark: `main` only, same version.
- [ ] Release tasker-service `v1.0.1` (pinned in `versions.yaml`) and deploy it: `make apply R=tasker-service`.
- [ ] Check each tag's PUBLISH and CHART are green; make the new charts `charts/tasker-service` and `charts/notification-service` Public.
- [ ] Create the Slack app (bot scope `chat:write`), invite it to `#alerts`, type the `notification-slack` and `notification-smtp` Secrets.
- [ ] Run homelab-infra's DevOps guide scenario "Move Tasker from PostgREST to tasker-service (once)" on the server.
- [ ] Rewrite any saved workflow's JavaScript code cards in Python.
- [ ] Retake [[Homelab UI page - Tasker]]'s screenshot with the new tabs and cards.
- [ ] Commit agent-evaluation's first version (its import contracts are in place, uncommitted).
