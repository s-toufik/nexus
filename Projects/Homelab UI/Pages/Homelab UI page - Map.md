---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-24
---

# Homelab UI page - Map

> **Route** `/map`, for everyone signed in · **reads** `/map.json` (written at start from `PORTAL_MAP`) · **code** `projects/portal/src/app/features/map/`
> How the services work together: one column per kind, a box per service, an arrow for each call, labelled with the path, the role, the database or the topic.

## What is what
```text
   UIs          Apps              Agents          Tools          Data         Platform
 ┌────────┐   ┌──────────────┐  ┌────────────┐  ┌───────────┐  ┌─────────┐  ┌──────────┐
 │homelab-│──►│portal-service│─►│ supervisor │─►│agent-tool-│  │postgres │  │ keycloak │
 │ui      │   ├──────────────┤  ├────────────┤  │box        │  ├─────────┤  ├──────────┤
 ├────────┤   │tasker-service│─►│ coder      │  └───────────┘  │ kafka   │  │ llm      │
 │open-   │──►│chat-bridge   │─►│ …          │                 └─────────┘  └──────────┘
 │webui   │   └──────────────┘  └────────────┘
 └────────┘
   ① a box      ② an arrow        ③ the panel: Calls / Called by, with the label of each arrow
```

| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | A service | Its name; its kind is its column. Pick it to light up its arrows and dim the others. |
| 2 | An arrow | One call, from the caller to the callee. |
| 3 | The panel | The picked service's description, what it **Calls** and what it is **Called by**, each with the label between them (`/api/agents/coder`, `agent:coder`, `writes tasker.runs`, `database`); pick one to move to it, **Esc** to let go. |

## Use it to
See what a change touches before making it: which apps call the one you change, which topics it writes, which agents need which role.

## How it works
homelab-infra renders `PORTAL_MAP` with the helper `homelab.map` from the apps registry, so a new app appears once its registry entry is deployed:

| From the registry | Becomes |
|---|---|
| every app | a box, `kind` from the entry (`app` by default), its `description` |
| `calls` | an arrow to each app named, labelled with the target's path |
| `client.roles` | an arrow to the app that owns each role, labelled with the role |
| `database` | an arrow to `postgres` |
| `kafka.write`, `kafka.read` | an arrow to `kafka`, `writes <topic>` or `reads <topic>` |
| `serviceMap.nodes`, `serviceMap.edges` | what is not an app: Open WebUI, Keycloak, PostgreSQL, Kafka, the LLM, the MCP servers |

`parseServiceMap` refuses a map with an unknown kind, two nodes of one name or an arrow to a node that does not exist; `layoutMap` places the columns in the order of `NODE_KINDS` (ui, app, agent, tool, data, platform) and draws the arrows as curves between them.

## Try it
1. ✋ Pick `chat-bridge` → it is called by `open-webui` and calls every agent.
2. 👀 Pick `kafka` → every topic, with the app that writes it and the apps that read it.
3. ✋ Add `calls: [notification-service]` to an app in the registry, release homelab-infra → a new arrow.

Back to [[Homelab UI pages]].
