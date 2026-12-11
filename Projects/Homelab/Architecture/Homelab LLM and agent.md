---
type: architecture
project: "[[Homelab]]"
order: 6
tags: [homelab, architecture, ai]
updated: 2026-12-11
---

# Homelab LLM and agent

> Local models served by llama-swap behind an OpenAI-compatible API; agents (agent-runtime, one pod per agent) that think with a remote or local model, act through tools (agent-toolbox) over MCP and hand work to each other over A2A; and a network fence so that the code the agent writes can't reach anything it shouldn't.

Previous: [[Homelab observability]] · Next: [[Homelab security model]]

**Do it:** [[Homelab - Run the LLM and agent]]

## Local models: the `llm` release
- **llama.cpp's `llama-server`** runs one model; **[[llama-swap]]** sits in front, starts the right `llama-server` for the model a request names, and stops it when idle. See [[Running LLMs locally]].
- `llm/llm/config.yml` lists the models: each is a command line (`-hf <repo>:<quantization>`, context size, threads) and a `ttl`.
- Two **groups**: `always-on` (`qwen3-8b`, `ttl: 0`, never unloaded) and `on-demand` (the others: loaded on first request, unloaded after 300 s idle, only one at a time — `swap: true`).
- The API is OpenAI's: `POST /v1/chat/completions` with `"model": "qwen3-8b"` — so any OpenAI client works ([[OpenAI-compatible API]]). Inside: `http://llm:8080/v1`; from devices: `https://<domain>:8090/v1` (signed in, or the `llm-gateway` API key).
- **Memory is the constraint**: 26 GiB limit on a 32 GiB machine. The always-on 8B plus one on-demand model fit; two big on-demand ones wouldn't, hence one at a time.
- `make llm-download MODELS=…` pre-downloads models (first use would otherwise wait for a multi-GB download); the release's timeout is 60 min for the same reason.

## The agents
```text
homelab-ui (Agent page, assistant) ─► /api/agent ───────► agent-supervisor ─ A2A (delegate_tasks) ─► agent-<name>
                                   ─► /api/agents/<name> ──────────────────────────────────────────► agent-<name>
tailnet device ─► <tailscale-ip>:8000 ─► agent-supervisor

agent-<name> ─┬─ OpenAI API ─► NVIDIA's API or llm
              ├─ MCP /mcp/<scope> ─► agent-toolbox ─► files, Python sandbox, grafana_*, mongodb_*, postgres_*
              ├─ conversations ─► MongoDB (database agent_<name>)
              └─ A2A tasks ─► PostgreSQL (table tasks_<name>)
```
- **One release per agent**, `agent-<name>` (supervisor, observation, analysis, coding, security, kitchen, travel), all the same agent-runtime image started with `AGENT=<name>` ([[Agent runtime agents]]). `agents:` in `environments/default.yaml` lists them; `apps/agent-<name>/values.yaml.gotmpl` gives each its name, its MongoDB database and its tasks table.
- **The supervisor** is the entry point (`:8000`, `/api/agent`): it answers what needs no data and calls the others by their service names (`AGENT_<NAME>_URL`). Each agent runs the loop: read the conversation, ask the model, run the tools it asks for, repeat ([[AI agents and sandboxing]]). The models: the homelab's `llm` and NVIDIA's API (key in Secret `agent-runtime`).
- **agent-toolbox** is an [[Model Context Protocol|MCP]] server: file tools on its own volume, a Python executor, and the tools it **republishes** from three other MCP servers, served **by scope** (`/mcp/<scope>`): each agent sees only its own.

## The MCP servers behind the toolbox
| Release | Tools appear as | Talks to | Read-only means |
|---|---|---|---|
| `grafana-mcp` | `grafana_*` | Grafana, with a service-account token | `--disable-write` |
| `mongodb-mcp` | `mongodb_*` | MongoDB as user `mcp` | user role `readAnyDatabase` |
| `postgres-mcp` | `postgres_*` | PostgreSQL as role `mcp` | `--access-mode=restricted`, role `pg_read_all_data` |

One switch per server in `environments/default.yaml` (`mcp.<server>.write`) sets **both** the server's flag and its account's rights — two locks, so a bug in one isn't enough to write.

The toolbox prefixes each remote tool (`list-databases` → `mongodb_list_databases`) so names are valid Python and never collide, and the Python executor can call them as functions.

## The fence
agent-toolbox runs code the model wrote. Assume that code can be wrong or manipulated (a prompt injection in a web page it read). Its [[NetworkPolicy]]:
- **in**: only the agents (pods labelled `homelab.io/role: agent`), MCP Inspector, Caddy, tailnet devices, on port 8001;
- **out**: DNS, Alloy's OTLP receivers (the node address `10.250.0.1`, ports 4317/4318: Alloy is on the host network), the three MCP servers, and the internet **except** private ranges (`10/8`, `172.16/12`, `192.168/16`, `100.64/10`, `169.254/16`).

So it can't reach PostgreSQL, MongoDB, Kafka, the LLM, your home network, the cloud metadata address, or the server itself. Its only way to data is through the MCP servers — and their read-only accounts. `make verify` checks the fence from inside the pod.

## Edge cases
- **MCP servers reject unknown `Host` headers** (DNS-rebinding protection). grafana-mcp needs `--allowed-hosts=grafana-mcp:8000`; mongodb-mcp refuses to listen on `0.0.0.0` without `MDB_MCP_DANGEROUS_HOST_BINDING`. A `403 host not allowed` is this, not auth.
- **Tools are re-read in the background**: the toolbox re-lists each MCP server's tools every 60 s, the agent the toolbox's; a change shows within a minute, with no restart.
- **A server down at start** is retried (5 s, then 10, 20, 40, every 60 s) and its tools join when it answers; one that goes down keeps its tools listed, and calls fail with a clear message until it's back. Why: Kubernetes has no start order ([[Start order and dependencies]]).
- **Too many tools** degrade a model's choices and fill its context: hence the allowlist (`categories` for Grafana).
- **Scraping keeps models loaded** — see llm-sd in [[Homelab observability]].

## Check yourself
1. A request names `qwen3-14b` while `ministral` is loaded. What does llama-swap do, and how long does the user wait?
> [!success]- Answer
> Both are in the `on-demand` group, which swaps: llama-swap stops `ministral` and starts `qwen3-14b` (`qwen3-8b`, always on, stays). The user waits for the unload and the model's load into memory, from several seconds to a minute or more, plus a multi-GB download if it was never downloaded.
2. Why is the agent-toolbox denied `192.168.0.0/16` and `169.254.0.0/16` specifically?
> [!success]- Answer
> `192.168.0.0/16` is the home network: the code must not reach your other devices or the router. `169.254.0.0/16` holds link-local addresses, including the cloud metadata address `169.254.169.254`, a classic target for stealing credentials.
3. With `mcp.postgres.write: true`, can the agent `DROP TABLE`? Read another account's Tasker workflows?
> [!success]- Answer
> No `DROP TABLE`: `pg_write_all_data` gives `INSERT`, `UPDATE` and `DELETE` but no DDL, and `mcp` owns no table. It *can* read every account's workflows: `pg_read_all_data` covers every table, and Tasker's lost its RLS when tasker-service took them over. That is why the full `postgres_*` set is given only to the `analysis` scope, a deliberate grant; kitchen gets aliases fixed to its own tables ([[Agent toolbox]]).
4. What is the *lethal trifecta*, and which leg does the fence cut?
> [!success]- Answer
> Private data, untrusted content and a way to send data out, all held by one agent. The fence cuts direct access to the private data: no database, home network or metadata address, so data comes only through the MCP servers' read-only accounts. The internet stays open, so the way out remains; plan approval and the screen step guard that leg.

## Go further
- [Model Context Protocol](https://modelcontextprotocol.io/) — the spec and concepts.
- [llama-swap](https://github.com/mostlygeek/llama-swap).
- [Anthropic: building effective agents](https://www.anthropic.com/research/building-effective-agents).
- [Simon Willison: the lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/).
