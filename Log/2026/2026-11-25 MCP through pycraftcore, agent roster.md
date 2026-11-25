---
type: log
date: 2026-11-25
projects: ["[[Agent runtime]]", "[[Agent toolbox]]", "[[pycraftcore]]"]
tags: [log, agents, mcp]
---

# 2026-11-25 MCP through pycraftcore, agent roster

## What we did
- **agent-runtime reaches MCP through pycraftcore.** `McpTool` and `McpToolProvider` speak to pycraftcore's `McpClient` port (`pycraftcore.mcp`). Only `ToolsDI` builds the implementation: one `SdkMcpClient` (`pycraftcore.mcp_sdk`, the official SDK with transport, retries, auth and request-id headers) per connector.
- `StreamableHttpSessionFactory`, `McpSessionFactory` and the domain `RefreshPolicy` are gone. pycraftcore's `McpRefresh` holds the numbers and `delay_after`.
- Two boundary tests: nothing under `src/agent_runtime/` imports `mcp` or `pycraftcore.mcp_sdk`, and in `bootstrap/` only `tools_di.py` does.
- It needs pycraftcore 7.1.0, whose models moved to `pycraftcore.application_configuration.model`. The direct `mcp` and `httpx2` dependencies gave way to the `mcp_sdk` extra.
- **The toolbox asks for a token.** The runtime's toolbox connector sends `Authorization: Bearer ${TOOLBOX_TOKEN}`, and Helm reads it from the `agent-toolbox-token` secret. A deployed agent gets a token that never expires from the toolbox's `POST /auth/token`.
- **`src` is a folder, not a package.** `src/__init__.py` is gone. Name, version and authors come from `bootstrap/application/application_metadata.py`, and `DEPLOYMENT_ENVIRONMENT` is a `ProcessSettings` field. A test checks that nothing imports `src`.
- **`python_executor`'s description is short.** It used to hold one Python stub per tool of the scope: signature, full return shape and first sentence. With the external MongoDB and PostgreSQL tools, it had no size limit. Now it is a lead sentence, five rules, the modules and the names of the callable tools: about 1.5k characters for any scope.
- **The supervisor knows its agents.** The list of agents (from their A2A cards) was written into `delegate_tasks`'s description. But every prompt shows a tool by its first sentence, so the planner saw "Hand tasks to other agents." and the names, never who does what.
- Now the plan and act steps get the agents of the `PeerDirectory` as `{agents}` (`prompts/agent_roster.py`). The supervisor's `plan.md` and `act.md` use it, and `delegate_tasks`'s description is short again.
- **The generic prompts name no toolbox tool.** The `python_executor` paragraphs and example left the generic plan and act prompts. Agents without the tool (observation, security) stopped paying for them.
- Small commits on `develop` in both repositories, each passing ruff, ty and pytest: agent-runtime 629 tests (then version 2.4.2), agent-toolbox 276 tests (then 1.3.2).

## What I learned
- A catalogue that shows each tool by its first sentence silently drops the rest. What the model needs to *choose* goes in the prompt, not deep in a tool's description: [[Tool descriptions]].
- A source folder that is a package (`src/__init__.py`) makes `ty` resolve the code from the installed editable copy, not from the checkout. In a separate worktree it checked the wrong files until the file was gone.
- To split staged work into small commits: build each commit's tree in a temporary `git worktree`, run the checks there, then move the branch with `git update-ref`. A dependency upgrade that the first change needs goes first, together with its lock file.

## Decisions
- [[Agent runtime decisions]]: the agents in the prompts, not a discovery tool; how to use a tool is in its description; MCP through pycraftcore's ports; `src` is a folder.
- [[Agent toolbox decisions]]: `python_executor` describes rules and names, not stubs.

## Next
- [ ] Try the supervisor on a real model: does it hand recipe questions to kitchen, and answer "which agents can you call?" from the list?
- [ ] Shorten the observation agent's description: it is now in every supervisor plan and act prompt, Loki tips included.
- [ ] Measure the tokens of a plan step that uses `python_executor` on the analysis scope, against the figures in [[LLM fundamentals]].
