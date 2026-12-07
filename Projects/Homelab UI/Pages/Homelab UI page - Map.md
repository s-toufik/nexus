---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-06
---

# Homelab UI page - Map

> **Route** `/map`, admins only · **reads** the cluster's own pods (Kubernetes API, 30 s refresh) and the same node gauges as [[Homelab UI page - Today|Today]] · **code** `src/app/features/map/`
> The cluster laid out like [[Homelab]]'s own diagram: who can reach what over the network, the gateway's sign-in flow, every service grouped by role, live pod states — click a service to follow what it talks to.

![[Homelab UI - Map.webp]]

## What is what
| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | Title & date | "Homelab map", today's date and time. |
| 2 | Networks | Who reaches what, and over which address range: the tailnet (devices, MagicDNS/HTTPS), Pods (one address per pod), Services (stable DNS names), Host ports (the few ports exposed outside the pod network), Outbound. The legend below reads its own dot colours and line styles. |
| 3 | Access diagram | Your devices and the internet both reach **Caddy** (the gateway) over the tailnet on HTTPS; Caddy's forward-auth (`oauth2-proxy → Keycloak`) checks every request before any page's own API path (`/api/*`) is reached. |
| 4 | Cluster summary | `k3s · namespace homelab · N pods · N ready`, the one-glance health number. |
| 5 | Agent pipeline | You → homelab-ui → agent-supervisor → a helper agent (Kitchen, Travel…) → its model provider; a parallel line for tool calls through agent-toolbox, and the datastores (Grafana, PostgreSQL, MongoDB) those agents and tools reach. |
| 6 | Node & services | CPU/Memory/Disk gauges for the node, then every service grouped **Gateway & security**, **Apps**, **LLM & tools** — a coloured dot for its state, a ready count, and a route (`https://` or a plain port) when one applies; click a card to open its detail panel and see what it talks to. |

## Use it to
Explain the homelab to someone new in one picture, or, as an admin, jump straight from "is X up?" to "what does X depend on, and who's reaching it?" without leaving the page.

## How it works
`MapStore` (shared with Today's gauges through `ControlCenterStore`) polls the Kubernetes API for every pod in the `homelab` namespace every 30 seconds and derives each service's `ServiceStatus` (`ready` / `needs a look` / `failed`) from its own workload's pods (`service-status.ts`). The network boxes, the access diagram and the agent pipeline are static layout (`map-layout.ts`) describing the homelab's own topology — not live data — while the node gauges and every service card's dot and ready count are live. Clicking a service opens `MapDetails` beside the layout on a wide screen, or as a bottom sheet (with background scroll locked, `ScrollLockService`) below 767px. A restartable workload (Deployment, StatefulSet, DaemonSet) gets a **Restart** action from its detail panel, calling the Kubernetes API directly.

## What the real homelab showed (2026-11-11)
See [[Homelab UI page - Account]] — every pod's own source address on this page's "Pods" range is the pod network's, not the real device or tailnet address, for the same hostPort NAT reason.

## Try it
1. 👀 Click a service card in **Apps** → its detail panel opens with what it depends on.
2. ✋ As an admin, click **Restart** on a Deployment that's misbehaving → a new pod replaces it, and the ready count catches up on the next 30-second refresh.

Back to [[Homelab UI pages]].
