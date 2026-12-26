---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-26
---

# Homelab UI page - Map

> **Route** `/map`, for everyone signed in · **reads** `/map.json` (written at start from `PORTAL_MAP`) · **code** `projects/portal/src/app/features/map/`
> Every service, collector, database and outside service of the homelab, in lanes, and an arrow for each way they connect: a call, data, a sign-in, telemetry, a secret, a delivery, what an operator runs.

## What is what
```text
 [ Find a service ]  ( Calls ) ( Data ) ( Sign-in ) ( Telemetry ) ( Secrets ) ( Delivery ) ( Runs )   ① ②
   UIs        Apps          Agents       Gateways and tools   Data              Platform     Outside
 ┌───────┐  ┌───────────┐  ┌─────────┐  ┌───────────┐        ┌ PostgreSQL ───┐  ┌────────┐  ┌──────┐
 │open-  │─►│chat-bridge│─►│supervis.│─►│ agent-llm │──────► │ ┌───────────┐ │  │Keycloak│  │ Groq │
 │webui  │  └───────────┘  └─────────┘  └───────────┘        │ │ a box per │ │  └────────┘  └──────┘
 └───────┘        ④ a lit arrow, labelled "/v1/chat/completions"│ │ database  │ │ ③ a group
                                                               └───────────────┘
 ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
 Observability   Alloy logs, receiver, events, Grafana ──► Loki, Tempo, Prometheus ──► exporters, Alertmanager   ⑤
                                                                      ⑥ the panel: namespace, group, Calls, Called by
```

| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | The search box | Dims every box whose name, description or namespace lacks a word you typed; **Enter** picks the first match. |
| 2 | The arrow kinds | One button per kind, with its colour and dash; calls and data show at first, the others when you press them. |
| 3 | A group | PostgreSQL frames a box per database, Kafka a box per topic. Picking the group lights its members. |
| 4 | A lit arrow | Picking (or hovering) a box lights its shown arrows with their labels: the route, the role, the database, the topic. |
| 5 | The Observability band | Below the lanes, in stages along its arrows: what collects, where it is stored, what is scraped or alerted. |
| 6 | The panel | Kind and namespace, description, its group or members, what it **Calls** and what it is **Called by** (kind · label), and the hidden kinds it still has; pick one to move to it, **Esc** to let go. |

## Use it to
See what a change touches before making it: which apps call the one you change, which database and topics it uses, which keys and secrets it reads, where its logs and traces go.

## How it works
homelab-infra renders `PORTAL_MAP` with the helper `homelab.map` from its registry, so a new app or component appears once its entry is deployed:

| From the registry | Becomes |
|---|---|
| every app | a box in the lane of its `kind` (`app` by default), namespace `apps`, its `description` |
| `calls` | call arrows, labelled with the target's `path` (or its map `api`) |
| `client.roles` | call arrows to the app owning each role, and a sign-in arrow to Keycloak |
| `database` | a box in the PostgreSQL group, and a data arrow to it |
| `kafka.write`, `kafka.read` | a box per topic in the Kafka group, `writes` or `reads` arrows |
| `secrets`, every app | a secret arrow to OpenBao, a telemetry arrow to Alloy receiver |
| a component's or an app's `map:` | boxes with a label, a kind, a description, a group and `links` |
| `databases:` | a box per database of a component (Keycloak, Open WebUI) |
| `consoles:` | call arrows from the consoles to the UIs behind them |
| `map.outside` | the services outside the cluster: GitHub, NVIDIA, Groq, Google, Slack, email, Healthchecks, Garage |

The helper fails the render when an arrow names no node, a kind is unknown or a name is used twice, so `make check` catches a typo. In the UI, `parseServiceMap` checks the same and reads older maps (an arrow without `kind` is a call); `layoutMap` stacks each lane (a group's members indented under it, framed), lays the Observability band in stages by the longest path of arrows inside it, and computes each arrow's curve and the middle point where its label goes.

## Try it
1. ✋ Pick `agent-llm` → called by every agent and Open WebUI's menus job, it calls NVIDIA, Groq, Google and llama-swap.
2. 👀 Press **Telemetry** → every app's arrow to Alloy receiver, and Alloy's to Loki, Tempo and Prometheus.
3. ✋ Type `chat` in the search box → Open WebUI, chat-bridge and the chat's jobs stay lit.
4. ✋ Add `map: {orders-api: {links: [{to: slack, kind: delivery}]}}` to an app, release homelab-infra → a delivery arrow to Slack.

Back to [[Homelab UI pages]].
