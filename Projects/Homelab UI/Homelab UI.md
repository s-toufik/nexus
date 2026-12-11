---
type: project
status: active
started: 2026-09
repos: [homelab-ui]
tags: [project, homelab-ui, frontend]
updated: 2026-12-11
---

# Homelab UI

> The homelab's app for everyone at home: one Angular app, served by the gateway, that shows each person only the pages they were given — assistants like Kitchen and Travel for the family, every tool of the [[Homelab]] and a live map of the cluster for admins — calm on a computer, comfortable on a phone.

## In one picture
![[Homelab UI.canvas]]

## Why it exists
- **One place for everything.** Grafana, Prometheus, Kafka UI and the others each have their own look and their own tab. Rebuilding them as pages gives one coherent control center ([[Homelab decisions]], 2026-11-07).
- **The agent in context.** Ask about an error on the Logs page without leaving it.
- **A real frontend to learn from.** Signals, dependency injection, lazy routes, streaming, a canvas editor, a strict layering rule — the skills of a modern frontend engineer.

## What it does
- **Center** (`/`): the first page, a globe of constellations where every page is a star; drag, zoom, fly to a group, click a star to open it — or pick one of four 3D styles instead of the sky, on Appearance.
- **Today** (`/today`): a short briefing — the date, a greeting, one or two sentences of what matters — then only what has something: waiting plans, the homelab in three numbers (admins), recent conversations.
- **Agents** (`/agents`): a live map of the Assistant and its agents as animated scenes, with lines when it asks one.
- **Assistant** (`/assistant`): conversations listed beside the open one, each tied to an agent, deletable one by one or all at once; plans wait in a card (Approve and run · Change it · Dismiss); a details column on wide screens. The drawer opens the assistant beside tool pages. Conversations are kept per account in the browser; agent-runtime's memory expires after 7 days.
- **Map** (`/map`, admins): the cluster laid out like homelab-infra, live pod states, click a service to follow what it talks to.
- **People** (`/people`, admins): every account beside the pages it can reach, as switches; add a person with a temporary password, reset one, or remove an account.
- **Issues** (`/issues`): report something broken with a few words and an optional screenshot; admins see every report, grouped Open/Fixed/Skipped.
- **⌘K** finds any page or conversation, or asks an assistant. A sidebar that folds to icons on iPad and computer (`[`); on the phone a slim top bar and a menu sliding from the left with the recent conversations.
- **Tool pages:** Status, Dashboards, Metrics, Logs, Traces, Kafka, Pipeline, Models, Tools, Tool UIs, Kubernetes (admins), Tasker — grouped **Observe** / **Operate** / **Automate**.
- **Kitchen** (`/kitchen`): a recipe and nutrition card — ingredients with live macros, method steps, tasting notes, versioned saves — talking to its own backend, [[Kitchen Atelier]]. The first page in **Life**, the fourth section alongside Observe/Operate/Automate.
- **Appearance** (`/appearance`): theme (Everyday: Navy, Light, Contrast, Blossom, Lilac, Forest; Storybook: Wizarding, Dragon Rider, Demigod, Regency; or Match my device), Center style, and which cast of characters the agents use — three independent choices, saved on the account. Side panels peek on hover, stay on click and resize.

## How it's built
| Part | Where | Role |
|---|---|---|
| The app | [[homelab-ui]] | Angular 21: standalone components, signals, zoneless, lazy routes |
| Served by | nginx in the image, behind Caddy | One HTTPS origin, one sign-in ([[Homelab gateway and sign-in]]) |
| Talks to | `/api/<tool>/…` routes on the gateway | Each tool's own API, path-allow-listed |
| Deployed by | [[Homelab deployment]] | Tag → image + chart → `versions.yaml` → `make apply R=homelab-ui` |

## Read it in this order
0. [[Homelab UI pages]] — every page, as you see it: an annotated screenshot of the real homelab, what each part is, what it's for, how it works.
1. [[Homelab UI structure]] — the shell, features and shared code, and the rule that keeps them apart.
2. [[Homelab UI state and streaming]] — signals stores, the gateway client, the agent's event stream.
3. [[Homelab UI Tasker]] — a workflow editor that runs its graphs on the server and follows them.
4. [[Homelab UI delivery]] — from `ng build` to a pod.

Then [[Homelab UI decisions]] and the guides: [[Homelab UI guides]].

## Knowledge it uses
[[Angular]] · [[Signals]] · [[Single-page application]] · [[Dependency injection]] · [[Feature-first architecture]] · [[Server-sent events]] · [[Unit tests and test doubles]] · [[Container image]] · [[Reverse proxy]] · [[CSRF]] · [[Cookies and sessions]] · [[Prometheus and PromQL]] · [[Loki and LogQL]] · [[Model Context Protocol]]

## Where it stands (2026-12-11)
- **Built, not yet released:** v2.12.0 — Tasker runs on the server through [[Tasker]] (tasker-service): cards drawn from the service's catalog, Run follows the run step by step, Cancel stops it; Workflows, Events and Admin tabs; Code cards are Python; notifications by Slack or email. PostgREST left Status and the Map; tasker-service and notification-service joined them ([[Homelab UI Tasker]]). v2.11.0 was never released. Screenshots still to retake.
- **Drawing:** [[Homelab UI - Workflows page.excalidraw|Workflows page]], in `Excalidraw/`.
- **Released:** v2.10.0 — every Ingredients view is paged, 50 rows at a time; Open Food Facts lists products before you type, and "Added here" reads **Custom** ([[Homelab UI page - Kitchen]]).
- **Released:** v2.9.0 — the Ingredients page filters by source, and the Ingredients and Recipes pages scroll on wide screens again ([[Homelab UI page - Kitchen]]). v2.8.2 dropped the retired OTel Collector and kafka-exporter from Status and the Map.

### Earlier (2026-11-20)
> [!note]- This section's older history is stale
> The "Released: v1.1.3" line below is from 2026-11-08 and predates the Draft 5 shell rework and the whole Kitchen feature ([[Homelab UI pages]] has the same caveat about its screenshot gallery). Treat it as "last confirmed," not a full changelog.
- **Released:** v1.1.3 (Tool UIs page, block names in Tasker, Kubernetes pod logs fix) — last version confirmed released at the time that line was written; `v2.5.1` is the latest tag; `v2.5.2` is built, not yet released, bundling several rounds of Kitchen work below plus a cross-cutting fix.
- **Kitchen page is done for now** (2026-11-20, see [[Homelab UI page - Kitchen]] for the full detail): a recipe/nutrition studio talking to [[Kitchen Atelier]], its Ingredients/Recipes sub-pages gained real search, delete, a mobile card layout, a shared full-ingredient-detail modal, and a decluttered phone header.
- **New shared primitive:** `shared/ui/scroll-lock/` — every modal backdrop across the app (not just Kitchen's) now traps background scroll on mobile instead of letting a touch-drag scroll the page underneath ([[Homelab UI decisions]], 2026-11-20).
- **Kubernetes page:** a CronJob's **Run now** now jumps straight to the new Job and its Logs/Shell work there too, resolved by the `job-name` label ([[Homelab UI page - Kubernetes]]).
- **Next:** see the [[Log]].
