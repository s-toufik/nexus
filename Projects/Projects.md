---
type: index
tags: [index]
updated: 2026-12-08
---

# Projects

What we build, and why. One folder per project: its note (start there), a canvas, architecture notes in reading order, decisions, guides and repository notes.

## The homelab platform
| Project | What it is | Guides |
|---|---|---|
| [[Homelab]] | The home server on Kubernetes: gateway and sign-in, data, observability, local LLMs, all deployed as one release train | [[Homelab guides]] |
| [[Homelab UI]] | The front door: every tool as a page, the agent beside every page, Tasker, Kitchen | [[Homelab UI guides]] |
| [[Kitchen Atelier]] | The recipe/nutrition API behind homelab-ui's Kitchen page: versioned recipes in MongoDB, a CIQUAL-backed ingredient catalog in PostgreSQL | [[Kitchen Atelier guides]] |
| [[Tasker]] | Runs homelab-ui's Tasker workflows on the server: tasker-api (owners, tasks, schedules, runs) and tasker-executor (graphs only), joined by Kafka | [[Tasker guides]] |
| [[Notification service]] | Sends notifications (email) and tracks their delivery; asked for over Kafka, REST or MCP | [[Notification service guides]] |

## The agent
| Project | What it is | Guides |
|---|---|---|
| [[Agent runtime]] | The AI agent: understand, plan, act, review; streamed over SSE; evaluated from outside | [[Agent runtime guides]] |
| [[Agent toolbox]] | Its hands: an MCP server with data, file and Python-sandbox tools, plus Grafana's, MongoDB's, PostgreSQL's and the notification service's | [[Agent toolbox guides]] |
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
            Homelab UI ──► Agent runtime ──MCP──► Agent toolbox ──► grafana/mongodb/postgres/notification MCP
                │               │                      │                    ▲
                │               └── kitchen agent ──────────────scope_kitchen┘
                ├── Kitchen page ──► Kitchen Atelier ──► MongoDB `kitchen`, PostgreSQL `homelab`.`kitchen`
                ├── Tasker pages ──► Tasker (api ──Kafka──► executor) ──card──► Notification service
                │               │                      │
                └───────────────┴──── all run on ──► Homelab (k3s, helmfile, kube-charts)
  pycraftcore ◄── used by Agent runtime, Agent toolbox, Kitchen Atelier, Tasker, Notification service, Web framework benchmark
  Archetype   ──► the layout they grew from; generated Pricelab's cores
  Agent evaluation ──► tests Agent runtime from outside, over its own API
```

New project: `Projects/<Project>/` with a note from the *Project* template, then a row here.
