---
type: project
status: active
started: 2026-09
repos: [homelab-ui, portal-service, chat-bridge]
tags: [project, homelab-ui, frontend]
updated: 2026-12-26
---

# Homelab UI

> What everyone at home sees of the homelab, all signed in with one Keycloak account: the **portal** at `https://homelab.<tailnet>` (Center, Today, Platform, Map), **Tasker** at `/tasker/` and **Kitchen** at `/kitchen/` — three Angular apps from one workspace — and the **chat** at `https://ai.<tailnet>`, Open WebUI talking to the agents through chat-bridge.

## In one picture
![[Homelab UI.canvas]]

```text
                       one Keycloak sign-in (realm homelab)
        ┌────────────────────────────┬──────────────────────────────┐
        ▼                            ▼                              ▼
 homelab.<tailnet>/            /tasker/   /kitchen/           ai.<tailnet>
 portal: Center, Today,        Tasker      Kitchen            Open WebUI
 Platform, Map                 (homelab-ui's three apps,      │ your token
        │                       one image, one nginx)         ▼
        │ /api/portal                │ /api/tasker …     chat-bridge ──► agent-<name>
        ▼                            ▼                        (OpenAI API → api2a)
 portal-service (preferences)   tasker-service, kitchen-atelier, notification-service
```

## Why it exists
- **One door to the homelab.** The portal lists every homelab UI on Platform, with each one's GitHub issues, and draws how the services work together on Map. The apps a person uses every day are one click away under **Apps**.
- **A chat that feels like Claude, without building one.** Open WebUI is a complete chat interface kept up by its own project; chat-bridge turns the agents into the OpenAI API it speaks, so [[Agent runtime]] stays as it is ([[Homelab UI decisions]]).
- **Each app on its own page.** Tasker and Kitchen are apps of their own, with their own sidebar and pages, sharing the portal's look, sign-in and appearance.
- **A real frontend to learn from.** Signals, dependency injection, an Angular workspace with a shared library, lazy routes, a canvas editor, OpenID Connect in the browser, a strict layering rule.

## What it does
- **Center** (`/`): a globe where every page and app is a star; drag, zoom, click a star to open it, or pick another style (Sky, Ferrofluid, Atlas, Starmap, Contour) on Appearance ([[Homelab UI page - Center]]).
- **Today** (`/today`): the date, a greeting, and your apps one click away ([[Homelab UI page - Today]]).
- **Platform** (`/platform`): every homelab UI as a card, grouped, with a filter, **Open** and **Issues**; admins-only cards for admins ([[Homelab UI page - Platform]]).
- **Map** (`/map`): the services in columns by kind and an arrow for each call; pick one to see what it calls and what calls it ([[Homelab UI page - Map]]).
- **Tasker** (`/tasker/`, role `app:tasker`): a workflow editor whose runs happen in [[Tasker]]; Workflows, Events and, for admins, Admin ([[Homelab UI page - Tasker]]).
- **Kitchen** (`/kitchen/`, role `app:kitchen`): recipes with live per-portion macros, versioned saves and the ingredient catalog, on [[Kitchen Atelier]] ([[Homelab UI page - Kitchen]]).
- **Chat** (`https://ai.<tailnet>`): conversations with each agent in Open WebUI, the agent's progress shown as its thinking ([[Homelab UI page - Chat]]).
- **Appearance** (`/appearance`, in every app): theme and Center style, saved on the account by portal-service ([[Homelab UI page - Appearance]]).
- **⌘K** finds any page or app and switches theme. A sidebar that folds to icons; on the phone a slim top bar and a menu sliding from the left.

## How it's built
| Part | Where | Role |
|---|---|---|
| The apps | [[homelab-ui]] | Angular 21 workspace: `projects/common` (shell, shared, styles) and the apps `portal`, `tasker`, `kitchen` |
| Signs in | `oidc-client-ts`, public client `portal`, PKCE, back at each app's `<base href>` | an access token kept fresh in the tab ([[OAuth 2.0 and OpenID Connect]]) |
| Served by | one nginx image behind the portal Ingress on `/` | `/`, `/tasker/`, `/kitchen/`; `/config.json`, `/platform.json`, `/map.json` written at start ([[Homelab gateway and sign-in]]) |
| Talks to | `/api/<app>/…` on the same origin, with `Authorization: Bearer` | each app checks the token and its role ([[Access tokens and resource servers]]) |
| Its own data | [[portal-service]] at `/api/portal` | each person's preferences, in PostgreSQL |
| The chat | Open WebUI in the namespace `chat`, and [[chat-bridge]] in `apps` | Open WebUI's connection forwards your token; chat-bridge turns each turn into an api2a call ([[Homelab UI chat]]) |
| Deployed by | [[Homelab deployment]] | tag → image + chart → promote pull request in homelab-infra → Argo CD |

## Read it in this order
0. [[Homelab UI pages]] — every page, as you see it.
1. [[Homelab UI structure]] — the workspace, the shell every app is built on, and the rule that keeps features apart.
2. [[Homelab UI state and streaming]] — signal stores and the one client every call goes through.
3. [[Homelab UI chat]] — Open WebUI, chat-bridge and the agents' stream.
4. [[Homelab UI Tasker]] — a workflow editor that runs its graphs on the server and follows them.
5. [[Homelab UI delivery]] — from `ng build` to a pod.

Then [[Homelab UI decisions]] and the guides: [[Homelab UI guides]].

## Knowledge it uses
[[Angular]] · [[Signals]] · [[Single-page application]] · [[Dependency injection]] · [[Feature-first architecture]] · [[Server-sent events]] · [[OpenAI-compatible API]] · [[Unit tests and test doubles]] · [[Container image]] · [[Reverse proxy]] · [[OAuth 2.0 and OpenID Connect]] · [[Access tokens and resource servers]]

## Where it stands (2026-12-26)
- **4.1.0** (homelab-ui), **2.0.0** (portal-service), **2.3.0** (chat-bridge), with homelab-infra 2.15.0.
- **4.1.0:** the Map shows every service, collector, database and outside service, in lanes with an Observability band, groups for the databases and topics, seven kinds of arrows and a search ([[Homelab UI page - Map]]).
- **The chat** has an **Auto-approve** toggle and an **Answered by** status, two Open WebUI filters on chat-bridge 2.3.0's fields ([[Homelab UI chat]], [[2026-12-26 Chat controls, answered by and the full Map]]).
- **Gone:** the Assistant and Agents pages, the assistant drawer, the agent casts, Issues and its `app:issues` role. The issue reports were exported to a local folder before their schema was dropped; problems are GitHub issues now, from each card on Platform.
- **Drawings:** [[Homelab - Portal split and Open WebUI.excalidraw]], the parts and how they talk; [[Homelab - Chat controls and answered by.excalidraw]]; [[Homelab - Service map.excalidraw]]; the Workflows page: [[Homelab UI - Workflows page.excalidraw|Workflows page]].
- **Next:** take screenshots of the 4.0 pages (the page notes keep pictures from before 3.0); drop the preference fields portal-service no longer uses (`cast`, `assistant_agent`, `assistant_model`, `auto_approve`).
