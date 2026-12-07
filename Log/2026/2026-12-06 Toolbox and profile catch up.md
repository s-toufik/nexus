---
type: log
date: 2026-12-06
projects: ["[[Agent toolbox]]", "[[Agent runtime]]", "[[Agent evaluation]]", "[[pycraftcore]]", "[[Homelab]]"]
tags: [log, documentation, alloy, mcp]
---

# 2026-12-06 Toolbox and profile catch up

## What we did
- **Every repository compared with the nexus, this time against actual commit history, not just version numbers.** Homelab UI and Kitchen Atelier were content-current (only their `updated` dates lagged a day); Archetype and the Web framework benchmark needed nothing real. Pricelab and agent-evaluation only have uncommitted work locally.
- **[[Agent toolbox]] 1.3.4:** telemetry to [[Grafana Alloy|Alloy]], pycraftcore 7.1.1, OpenTelemetry 1.46.
- **[[Agent runtime]] was two versions behind its own docs.** 2.4.3–2.4.6 added `STORAGE_FALLBACK` (several replicas can now share MongoDB/PostgreSQL instead of each silently falling back to its own SQLite file) and `RunningTurn`/`PeerTask` (a turn, and the peer tasks it delegated, now clean up exactly once however many times the web server's own cancel reaches the controller), on top of the Alloy/pycraftcore 7.1.1 bump. See [[Agent runtime decisions]] and [[Agent runtime turn]].
- **[[pycraftcore]] 7.1.0–7.1.1 were fully undocumented.** MCP got ports (`mcp`, framework-free; `mcp_sdk`, the official SDK), with a minimal `web_starlette` toolkit underneath `mcp_sdk.create_app`; both agent-runtime and agent-toolbox now reach MCP through them instead of each rolling its own client. 7.1.1 also fixed OpenTelemetry 1.46's log-processor shutdown signature. New guide: [[pycraftcore - Use MCP ports]].
- **[[Homelab]]'s own "Where it stands" hadn't moved since 2026-11-08**, through the whole Kitchen Atelier rollout, the Alloy migration and four rounds of version bumps — rewritten.
- **`OTEL_HOST` is described as an OTLP receiver**, Alloy in the homelab, in the agent-toolbox and agent-runtime READMEs and their *Configure it* and *Run it locally* guides.
- **homelab-ui README pictures:** Center, Status, Map and Kubernetes recaptured from the live homelab, masked (`<HOMELAB_DOMAIN>`, `<server>`, `<tailscale-ip>`, `<pod-ip>`, `you`): Status and Map no longer show the retired OTel Collector and kafka-exporter.
- **The GitHub profile** (`github_showcase`, outside the nexus): what it features now (Kitchen Atelier since 2026-11-18), Alloy on the cluster card, the vertical nexus graph that scales with the vault.

## Restructured, on request
- **GitHub showcase removed from the nexus.** The user had it taken out entirely (note, guide, repo note); the actual `github_showcase` repo and the live profile are untouched — they never depended on the nexus.
- **Agent evaluation is now its own project**, not a repo nested under [[Agent runtime]]: its architecture note, guide and repo note moved to `Projects/Agent evaluation/`, with a new project note, guides index and decisions note.

## Next
- [ ] Rebuild the [[Homelab UI pages]] gallery: its annotated pictures predate the Draft 5 shell, and Center, Today, Agents, Map, People, Issues and Appearance have no page note yet.
- [ ] Recapture the other homelab-ui README pictures: they still show the account's real name in the sidebar.
- [ ] Resolve Pricelab's local-vs-GitHub repo list: `pricelab-core`, `pricelab-retriever`, `pricelab-domain` and `pricelab-doc` all exist locally now; the project note still says two of them aren't checked out and doesn't mention the other two at all.
