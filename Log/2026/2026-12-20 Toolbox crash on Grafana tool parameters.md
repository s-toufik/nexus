---
type: log
date: 2026-12-20
projects: ["[[Homelab]]", "[[Agent toolbox]]", "[[pycraftcore]]"]
tags: [log, homelab, mcp, agent-toolbox, pycraftcore]
---

# 2026-12-20 Toolbox crash on Grafana tool parameters

## What we did
- **Once Grafana's MCP server answered (homelab-infra 2.2.3), the toolbox crashed at boot.** Binding the `observation` and `security` scopes builds a Python signature from each tool's parameter names, and Grafana's tools have `for`, `from` and `filter-query`: `ValueError: 'for' is not a valid parameter name`, then `CrashLoopBackOff`. Before the restart, the same error inside the reconciler had silently ended its loop, which is why the scopes stayed empty.
- **pycraftcore 9.1.1:** the MCP tool server gives a parameter that isn't a Python identifier a safe name (`for_`, `filter_query`) and maps it back to the remote name on the call. Released to PyPI.
- **agent-toolbox 2.0.3:** on pycraftcore 9.1.1; a failed publish is logged and the loop goes on. Its release deployed it: homelab-infra v2.2.4 (`deploy(agent-toolbox): 2.0.3`).
- **Checked:** the toolbox pod runs 2.0.3 with 0 restarts, Grafana `UP`, 84 MCP tools discovered, and the observation agent lists the `grafana_` tools.
- Drawing: [[Homelab - Toolbox crash on Grafana tool parameters.excalidraw]].

## What I learned
- [[Model Context Protocol]]: a tool's parameter names are JSON keys, not Python identifiers. Code that turns them into Python signatures must rename them and keep the mapping.
- A background loop that dies on an exception must log it and keep going; otherwise the service looks healthy while doing nothing.

## Next
- [x] `make restart APP="<name> …"` to restart a list of apps by name ([[2026-12-20 Deployment messages, versions and restart]]).
- [ ] Watch the agents' tool lists for flapping after a toolbox restart.
