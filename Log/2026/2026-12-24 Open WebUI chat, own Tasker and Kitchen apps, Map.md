---
type: log
date: 2026-12-24
projects: ["[[Homelab]]", "[[Homelab UI]]"]
tags: [log, homelab, homelab-ui, open-webui, angular, keycloak]
---

# 2026-12-24 Open WebUI chat, own Tasker and Kitchen apps, Map

## What we did
- **The chat is Open WebUI** (chart 19.3.0, slim image) in the namespace `chat`, at `https://chat.<tailnet>`: Keycloak client `open-webui` with PKCE and the `homelab-api` scope, roles from the `groups` claim, no password sign-in, PostgreSQL `open_webui` with `vector`, a 2 GiB volume ([[Homelab UI chat]]).
- **[[chat-bridge]] 1.0.0**, a new repository: the agents as an OpenAI-compatible API, each agent a model, the person's token passed on, the agent's progress as reasoning. The agent runtime didn't change.
- **homelab-ui 4.0.0** is an Angular workspace: the portal (Center, Today, Platform, Map, Appearance), Tasker at `/tasker/` and Kitchen at `/kitchen/`, one image. Assistant, Agents, the drawer, the casts and Issues are gone. Platform shows cards with **Issues** links; Map draws `/map.json` ([[Homelab UI page - Platform]], [[Homelab UI page - Map]]).
- **portal-service 2.0.0** drops the issues feature and its schema; the reports were exported first.
- **homelab-infra 2.5.0**: the `chat` chart, `homelab.map` and `homelab.github`, `PORTAL_MAP`, the `Apps` group, database extensions, client scopes on platform clients, `app:issues` removed.
- Released and deployed: homelab-ui 4.0.0 (homelab-infra v2.4.1), homelab-infra v2.5.0, portal-service 2.0.0 (v2.5.1). Every application Synced and Healthy; `/tasker/`, `/kitchen/`, `/platform.json` (every card with its issues) and `/map.json` answer; migration 003 dropped the `issues` schema.
- **homelab-infra 2.5.2**: Open WebUI answers only its own origin (`CORS_ALLOW_ORIGIN`, the default `*` let any site read it) and writes its static files on its volume (`STATIC_DIR`), so its start no longer logs `Permission denied`. Checked live: no `access-control-allow-origin` for another origin, the static files served, a clean start.
- **chat-bridge 1.0.0** released once its repository had the release bot's two secrets (homelab-infra v2.5.3): Synced and Healthy, `/v1/models` lists the seven agents, also from Open WebUI's pod, and a call without a token gets 401.
- Drawing: [[Homelab - Portal split and Open WebUI.excalidraw]]. Decisions: [[Homelab UI decisions]], [[Homelab decisions]]. Guide: [[Homelab - Talk with the agents]].

## What I learned
- [[OpenAI-compatible API]]: a bridge that speaks it turns any backend into a model for every client that speaks it; streaming `reasoning_content` shows progress as thinking.
- [[TLS and certificates]]: Let's Encrypt issues at most 5 certificates for one exact set of names in 7 days. A homelab rebuilt several times in a week can run out for a name, and the Tailscale proxy then fails the handshake until the window passes.

## Decisions
- Open WebUI over an own chat; a bridge over changing the agents; GitHub issues over the Issues feature; one image with three apps; the map from the registry ([[Homelab UI decisions]]).

## Next
- [x] Set the release secrets on chat-bridge, release 1.0.0, and check the chat lists the agents.
- [ ] `chat.<tailnet>` gets its certificate once the Let's Encrypt window passes; then sign in once and ask the supervisor.
- [ ] Screenshots of the 4.0 pages.
- [ ] Drop the preference fields portal-service no longer uses.
