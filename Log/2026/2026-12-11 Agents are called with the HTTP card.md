---
type: log
date: 2026-12-11
projects: ["[[Tasker]]", "[[Homelab UI]]", "[[Homelab]]"]
tags: [log, tasker, agents, release]
---

# 2026-12-11 Agents are called with the HTTP card

## What we did
- **Why it came up.** The supervisor's reports were thin: Tasker sent no model, so every Agent card ran on the agent's default, the first model it lists and the smallest. A Model field was designed, then dropped: an agent's A2A endpoint is a JSON-RPC `POST`, and the HTTP card can already send it with any option, the model included ([[Tasker decisions]]).
- **The supervisor still delegates** when a workflow calls it: its peers get the same model and run without asking. It must not need an answer from you, which a workflow can't give: `autoApprove` on, and a prompt that says not to ask.
- **tasker-service 2.0.0.**
  - The Agent card is gone, with its port, its A2A gateway and the `AGENTS` settings; the boolean field type and `CardSettings.flag`, which only it used, too.
  - An HTTP card may wait 600 seconds (60 before).
  - With `Content-Type: application/json` and a JSON body, placeholders are filled inside its strings and escaped (pycraftcore's `resolve_all`), so a prompt or an answer with quotes and line breaks can't break the request. Any other body is filled as text, as before.
  - The README has a "Call an agent" recipe.
- **homelab-ui 2.12.1:** the agent icon is gone; the palette, built from `GET /v1/cards`, lost the card by itself.
- **homelab-infra:** `AGENTS` and `AGENT_SUPERVISOR_URL` removed from tasker-service's values; its NetworkPolicy keeps the agents' `8000` and gains Prometheus's `9090`, so an HTTP card can query PromQL; `versions.yaml` pins tasker-service `2.0.0` and homelab-ui `2.12.1`.
- **No migration.** Only test workflows held Agent cards: they are deleted by hand before the deploy, with their runs (runs outlive their workflow, and a stored Agent card no longer loads).
- **Two daily workflows** ([[Tasker - Watch the homelab every day]]): the supervisor's inspection of the services to `#services-watcher`; Prometheus's CPU, memory, temperature, disks, network and internet numbers, turned into a report by a Code card, to `#servers-watcher`. Checked before writing: the reply's shape against agent-runtime's A2A app, each card against tasker-service's models, the script in the real sandbox runner.
- **Drawings:** [[Tasker service - Call an agent with the HTTP card.excalidraw|Call an agent with the HTTP card]] (new); Pods, Card models, Domain and Run a workflow no longer show the Agent card.

## Next
Replaces the Next list of [[2026-12-11 Import contracts replace the architecture tests]].
- [ ] Delete the workflows, favourites and runs that hold Agent cards, then deploy tasker-service `v2.0.0` and homelab-ui `v2.12.1`.
- [ ] Build the two watcher workflows and run each once.
- [ ] Check each tag's PUBLISH and CHART are green; make the new charts `charts/tasker-service` and `charts/notification-service` Public.
- [ ] Type the `notification-slack` and `notification-smtp` Secrets if not done; invite the Slack app to both channels.
- [ ] Run homelab-infra's DevOps guide scenario "Move Tasker from PostgREST to tasker-service (once)" on the server, if not done.
- [ ] Rewrite any saved workflow's JavaScript code cards in Python.
- [ ] Retake [[Homelab UI page - Tasker]]'s screenshot with the new tabs and cards.
- [ ] Commit agent-evaluation's first version (its import contracts are in place, uncommitted).
