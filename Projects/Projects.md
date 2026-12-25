---
type: index
tags: [index]
updated: 2026-12-20
---

# Projects

What we build, and why. One folder per project: its note (start there), a canvas, architecture notes in reading order, decisions, guides and repository notes.

## The homelab platform
| Project | What it is | Guides |
|---|---|---|
| [[Homelab]] | Two servers in one k3s cluster on the tailnet: sign-in, secrets, data, observability, local LLMs, every platform UI behind Keycloak, all deployed by Argo CD from homelab-infra's newest tag | [[Homelab guides]] |
| [[Homelab UI]] | The front door: the assistant and its agents, Tasker, Kitchen, issues, a launcher for every platform UI; preferences and issues kept by [[portal-service]] | [[Homelab UI guides]] |
| [[Kitchen Atelier]] | The recipe/nutrition API behind homelab-ui's Kitchen page: versioned recipes and a CIQUAL-backed ingredient catalog in PostgreSQL | [[Kitchen Atelier guides]] |
| [[Tasker]] | Runs homelab-ui's Tasker workflows on the server: tasker-service stores them, schedules them and runs their cards with a pool of run workers | [[Tasker guides]] |
| [[Notification service]] | Sends notifications (Slack, email) and tracks their delivery; asked for over Kafka | [[Notification service guides]] |

## The agent
| Project | What it is | Guides |
|---|---|---|
| [[Agent runtime]] | The AI agent: understand, plan, act, review; streamed over SSE; evaluated from outside | [[Agent runtime guides]] |
| [[Agent toolbox]] | Its hands: an MCP server with data, file and Python-sandbox tools, plus Grafana's and PostgreSQL's | [[Agent toolbox guides]] |
| [[Agent LLM]] | Its models: the LLM gateway on LiteLLM, one address for every model, fallbacks, thinking on demand, a key per client | [[Agent LLM guides]] |
| [[Agent evaluation]] | Tests the running agent from outside: code checks and a judge model over real conversations | [[Agent evaluation guides]] |

## Foundations and templates
| Project | What it is | Guides |
|---|---|---|
| [[pycraftcore]] | The shared Python foundation: config, logging, telemetry, resilient HTTP, web toolkits, repositories, sandbox | [[pycraftcore guides]] |
| [[Archetype]] | Hexagonal project templates for Python, C++ and Rust | [[Archetype - Start a new project]] |

## Experiments and side projects
| Project | What it is | Guides |
|---|---|---|
| [[Web framework benchmark]] | FastAPI vs Litestar vs BlackSheep on the same realistic shop (done) | [[Web framework benchmark guides]] |
| [[Pricelab]] | A pricing platform: C++ and Rust cores, at their first commit | [[Pricelab - Build and test the cores]] |

## How they fit
```text
            Homelab UI ──► Agent runtime ──MCP──► Agent toolbox ──► grafana-mcp, postgres-mcp
                │               ├──OpenAI API──► Agent LLM ──► NVIDIA, Groq, Google, llama-swap
                │               │                                           ▲
                │               └── kitchen agent ──────────────scope_kitchen┘
                ├── Kitchen page ──► Kitchen Atelier ──► PostgreSQL `kitchen_atelier`
                ├── Tasker pages ──► Tasker ──Kafka──► Notification service ──► Slack, email
                ├── preferences, issues ──► portal-service
                │               │                      │
                └───────────────┴──── all run on ──► Homelab (k3s, Argo CD, kube-charts)
  pycraftcore ◄── used by Agent runtime, Agent toolbox, Kitchen Atelier, Tasker, Notification service, portal-service, Web framework benchmark
  Archetype   ──► the layout they grew from; generated Pricelab's cores
  Agent evaluation ──► tests Agent runtime from outside, over its own API
```

New project: `Projects/<Project>/` with a note from the *Project* template, then a row here.
