---
type: path
track: Projects
time: ~12 h
projects: ["[[Agent toolbox]]", "[[Agent runtime]]", "[[Homelab UI]]", "[[Homelab]]"]
tags: [path, project]
updated: 2026-12-24
---

# Project - A feature across three repos

> **Goal:** ship one real capability through the whole system — a new tool in the toolbox, in an agent's scope, used by the agent, proven by an evaluation case, running on the homelab.
> **Time:** ~12 h over several sessions.
> **Before:** [[Path - Tools and safety]] · [[Path - Proving it works]] · [[Path - Shipping changes]]. **Then:** [[Project - Game day]]. **All paths:** [[Paths]]

## The feature: `nexus_search`
A tool that searches markdown notes in the toolbox's working directory by keyword and returns matching titles with a line of context — so the agent can answer from your notes. (Copy a few nexus notes into the working directory to try it.)

## Steps
1. **The tool** (agent-toolbox), following [[Agent toolbox - Add a tool]]: input `{query, limit}`, output `{matches: [{file, line}]}`, descriptions written for the model, confined to the working directory; raise `ToolFailure` on a bad query.
2. **Tests:** unit tests next to the file tools; `make check` green; the parity contract test still passes.
3. **In a scope:** add it to the `coding` scope ([[Agent toolbox - Add or change a scope]]); `python_executor` code calling `nexus_search(query="Keycloak")` returns the same as a direct call.
4. **Release** it: [[Agent toolbox - Release a version]]. The tag deploys itself; Slack says `Deployed agent-toolbox <version>`, and `make show-versions` shows it.
5. **Discovered, not configured:** within a minute the `coding` agent lists it, with no restart and no change in agent-runtime — explain why (the toolbox's log lists each scope's tools).
6. **The agent uses it:** in the chat, model `supervisor`, "What do my notes say about PKCE?" → a plan with `nexus_search`, "yes", then an answer citing files; the thinking shows the supervisor handing it to `coding`.
7. **Prove it:** an evaluation case (capability `nexus`, `UsesAll(…)`, `Contains(…)` on a fact from a note), 3 runs ([[Path - Proving it works]]). [[Agent evaluation]] first needs a client-credentials token of its own: that is part of the work.
8. **Observe it:** find the tool call in Tempo and the toolbox's log line with the same request id.

## Done when
Every step's result is real, and you can draw the path of one question from the browser through the agent and the toolbox to the file — with the layer that would stop a misuse at each hop.

## Reward
This is a senior engineer's week: one feature, three repositories, a release, a deployment, tests, an evaluation and the signals to prove it. Write it up in a [[Log]] entry.
