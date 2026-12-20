---
type: project
status: active
started: 2026-09
repos: [homelab-ui, portal-service]
tags: [project, homelab-ui, frontend]
updated: 2026-12-20
---

# Homelab UI

> The homelab's app for everyone at home: one Angular app, the portal at `https://homelab.<tailnet>`, signed in with Keycloak, that shows each person only the pages their roles open — the assistant and its agents for everyone, Kitchen, Tasker and Issues for those given them — calm on a computer, comfortable on a phone.

## In one picture
![[Homelab UI.canvas]]

## Why it exists
- **One door to the homelab's own apps.** The assistant, Tasker, Kitchen and Issues share one look, one sign-in and one navigation; operator tools (Grafana, Argo CD, OpenBao) keep their own pages on their own names ([[Homelab gateway and sign-in]]).
- **The assistant in context.** The drawer opens a conversation beside any page.
- **A real frontend to learn from.** Signals, dependency injection, lazy routes, streaming, a canvas editor, OpenID Connect in the browser, a strict layering rule — the skills of a modern frontend engineer.

## What it does
- **Center** (`/`): the first page, a globe where every page is a star; drag, zoom, click a star to open it, or pick another style (Sky, Ferrofluid, Atlas, Starmap, Contour) on Appearance.
- **Today** (`/today`): a short briefing — the date, a greeting, one or two sentences of what matters — then only what has something: plans waiting for you, recent conversations.
- **Assistant** (`/assistant`, `/assistant/<id>`): conversations listed beside the open one, each tied to an agent; plans wait in a card (Approve and run · Change it · Dismiss). Conversations are kept by each agent, per account, and expire after 7 days ([[Agent runtime]]).
- **Agents** (`/agents`): a live map of the Assistant and its agents as animated scenes, from each agent's activity.
- **Tasker** (`/tasker`, role `app:tasker`): a workflow editor whose runs happen in [[Tasker]]; Workflows, Events and, for admins, Admin.
- **Kitchen** (`/kitchen`, role `app:kitchen`): a recipe and nutrition card — ingredients with live macros, method steps, tasting notes, versioned saves — on [[Kitchen Atelier]]; Recipes and Ingredients pages.
- **Issues** (`/issues`, role `app:issues`): report something broken with a few words and an optional screenshot; admins see every report.
- **Platform** (`/platform`): the platform UIs at their own addresses, grouped — Argo CD, Grafana, OpenBao, Keycloak; admins-only links for admins ([[Homelab UI page - Platform]]).
- **Appearance** (`/appearance`): theme (Navy, Light, Contrast, Blossom, Lilac, Forest; Storybook: Wizarding, Dragon Rider, Demigod, Regency; or Match my device), Center style, and the cast of characters the agents use — saved on the account by portal-service.
- **⌘K** finds any page or conversation, or asks the assistant. A sidebar that folds to icons; on the phone a slim top bar and a menu sliding from the left.

## How it's built
| Part | Where | Role |
|---|---|---|
| The app | [[homelab-ui]] | Angular 21: standalone components, signals, zoneless, lazy routes |
| Signs in | `oidc-client-ts`, public client `portal` of the realm `homelab`, PKCE | an access token kept fresh in the page ([[OAuth 2.0 and OpenID Connect]]) |
| Served by | nginx in the image, behind the portal Ingress on `/` | one HTTPS origin; `/config.json` gives the issuer and client id ([[Homelab gateway and sign-in]]) |
| Talks to | `/api/<app>/…` on the same origin, with `Authorization: Bearer` | each app checks the token and its role ([[Access tokens and resource servers]]) |
| Its own data | [[portal-service]] at `/api/portal` | preferences and reported issues, in PostgreSQL |
| Deployed by | [[Homelab deployment]] | tag → image + chart → promote pull request in homelab-infra → Argo CD |

## Read it in this order
0. [[Homelab UI pages]] — every page, as you see it: an annotated screenshot of the real homelab, what each part is, what it's for, how it works.
1. [[Homelab UI structure]] — the shell, features and shared code, and the rule that keeps them apart.
2. [[Homelab UI state and streaming]] — signals stores, the gateway client, the agent's event stream.
3. [[Homelab UI Tasker]] — a workflow editor that runs its graphs on the server and follows them.
4. [[Homelab UI delivery]] — from `ng build` to a pod.

Then [[Homelab UI decisions]] and the guides: [[Homelab UI guides]].

## Knowledge it uses
[[Angular]] · [[Signals]] · [[Single-page application]] · [[Dependency injection]] · [[Feature-first architecture]] · [[Server-sent events]] · [[Unit tests and test doubles]] · [[Container image]] · [[Reverse proxy]] · [[OAuth 2.0 and OpenID Connect]] · [[Access tokens and resource servers]]

## Where it stands (2026-12-20)
- **Deployed:** 3.1.0, the version in homelab-infra's `gitops/releases/homelab-ui.yaml`.
- **3.0.0** is the portal of the rebuilt homelab: it signs in with Keycloak itself and sends a Bearer token to each app; preferences and issues live in portal-service; conversations are read from each agent. The operator pages (Status, Dashboards, Metrics, Logs, Traces, Kafka, Pipeline, Models, Tools, Tool UIs, Kubernetes, Map, People, Account) are gone: Grafana, Argo CD and Keycloak's own console do that work ([[Homelab UI decisions]]).
- Screenshots of the 3.0 pages are still to take; the remaining page notes keep their earlier pictures.
- **3.1.0:** signs in without the 10 s wait, and the Platform page ([[2026-12-19 Portal starts at once, Platform page, issues role, make logs]]).
- **Drawing:** [[Homelab UI - Workflows page.excalidraw|Workflows page]], in `Excalidraw/`; the portal's start, launcher and issues role: [[Homelab - Portal start, launcher, issues and logs.excalidraw]]. What each page does, stage by stage: [[Homelab - What happens when you use the portal.excalidraw]].
- **README and `docs/development.md` rewritten for 3.x** (2026-12-20): *Using homelab-ui* and *Working on homelab-ui*; the 16 screenshots of removed pages are gone.
- **The Platform page gains a card per infrastructure UI** with homelab-infra 2.4.0: Headlamp, Kafka UI, Prometheus, Alertmanager, both Alloy pipelines and llama-swap, all `adminOnly` ([[2026-12-20 Platform UIs on the portal]]).
- **Next:** take the 3.x screenshots.
