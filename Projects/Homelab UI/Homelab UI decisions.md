---
type: decisions
project: "[[Homelab UI]]"
tags: [homelab-ui, decisions]
updated: 2026-12-26
---

# Homelab UI decisions

Newest first.


## 2026-12-26 — Chat controls are Open WebUI filters; the bridge stays OpenAI
- **Context:** the chat needed an Auto-approve switch and the models that answered.
- **Decision:** chat-bridge reads one more request field, `agent_auto_approve`, and puts `agent_answered_by` on the last chunk of an answer. Two Open WebUI filters, kept in homelab-infra, turn them into UI: a toggle whose `inlet` sets the field, and a `stream` hook that shows the models as the message's status.
- **Why:** chat-bridge stays an OpenAI-compatible API that any client can use; only the filters know Open WebUI's events.
- **Alternatives:** chat-bridge emitting Open WebUI's own `event` chunks (ties the bridge to one UI); the models in the answer's text (it would be part of the conversation the agent reads back).

## 2026-12-26 — The Map draws lanes, groups and kinds of arrows
- **Context:** with every component, database and collector, the Map has about 70 boxes and 150 arrows.
- **Decision:** a lane per kind, Observability as a band below them in stages along its arrows, groups framed around their members, and seven kinds of arrows of which only calls and data show at first; labels show on the arrows of the picked box, and a search dims the rest.
- **Why:** all arrows at once are unreadable; showing a kind on demand and lighting one box at a time keeps the whole map on one page.

## 2026-12-24 — Open WebUI is the chat, behind a bridge to the agents
- **Context:** the Assistant and Agents pages were a chat interface built by hand: conversations, streaming, plans, scenes. Keeping it level with the chat interfaces people use every day was a project of its own.
- **Decision:** the chat is Open WebUI at `https://ai.<tailnet>`, signed in with Keycloak. Its one connection is chat-bridge, an OpenAI-compatible API where each agent is a model and each message one agent turn, with the person's own token passed on. The Assistant, Agents, the assistant drawer and the agent casts are removed from homelab-ui.
- **Why:** Open WebUI brings the interface (history, markdown, code, phone layout, thinking blocks) and keeps improving it; the bridge speaks the API it already understands, so the agent runtime is unchanged and every agent still decides on the caller's token.
- **Consequences:** chats are kept by Open WebUI, per account, in its own database; the agents keep their turns by chat id. Open WebUI's background model calls (titles, tags, follow-ups) are off, since each would be an agent turn.

## 2026-12-24 — Tasker and Kitchen are apps of their own
- **Context:** Tasker and Kitchen were pages of the portal, under its sidebar, beside every other page.
- **Decision:** homelab-ui is an Angular workspace: a library `common` (the shell, the sign-in, the styles) and three apps, `portal`, `tasker` and `kitchen`, built into one image and served at `/`, `/tasker/` and `/kitchen/`.
- **Why:** each app gets its own sidebar and pages, downloads only its own code and can be opened alone, while the shell, the sign-in and the look stay one code base. One origin keeps one sign-in and one Ingress.
- **Consequences:** an app is a `ShellApp`, its routes and its features; a new app is a new project in the workspace and a `location` in nginx ([[Homelab UI structure]]).

## 2026-12-24 — Problems are GitHub issues, linked from each card
- **Context:** Issues stored reports in portal-service, with a screenshot, apart from the code they were about.
- **Decision:** Issues, its role `app:issues` and portal-service's issues schema are removed. Every Platform card has an **Issues** link to its repository's GitHub issues, derived in homelab-infra from its own repository address.
- **Why:** a problem is fixed in a repository, and its issues are where the fix is tracked, discussed and closed with a commit; a second tracker in the portal only had to be copied there.
- **Consequences:** the existing reports were exported before the schema was dropped; portal-service keeps only preferences.

## 2026-12-24 — The Map is drawn from the apps registry
- **Context:** the old Map page was its own data, kept by hand, and went with the operator pages in 3.0.
- **Decision:** homelab-infra renders `PORTAL_MAP` from the apps registry — `kind`, `description`, `calls`, client roles, databases, Kafka topics — plus `serviceMap` for what is not an app; the portal draws it.
- **Why:** the registry already says who calls whom to give each app its routes, roles and NetworkPolicy; drawn from it, the map is never out of date.
- **Consequences:** a new app appears on the Map when it is deployed; an arrow the registry does not know goes in `calls` or `serviceMap.edges`.

## 2026-12-24 — The runtime settings are files, not nginx text
- **Context:** nginx returned `PORTAL_LINKS` inside a quoted `return 200 '…'`. A description with an apostrophe closed the quote, nginx refused its configuration and the new pod never started.
- **Decision:** at start, `40-portal-files.sh` in `/docker-entrypoint.d/` writes `config.json` and `platform.json` to `/tmp/portal/`; nginx serves them with `alias`.
- **Why:** the values are data; once they are files, no character in them can change nginx's configuration, and the start fails at once when `OIDC_ISSUER` or `OIDC_CLIENT_ID` is missing.
- **Consequences:** `PORTAL_LINKS` may hold any JSON text; `/tmp` is the pod's writable volume.

## 2026-12-19 — No silent sign-in in an iframe
- **Context:** every new tab stayed blank for about 10 s. With no sign-in in the tab, `oidc-client-ts` tried a silent sign-in in a hidden iframe; the portal's Content-Security-Policy (`default-src 'self'`, no `frame-src`) blocks framing Keycloak, so it waited for its timeout before redirecting.
- **Decision:** no sign-in → redirect to Keycloak at once; an expired one → renew with the refresh token; no refresh token → redirect. The iframe is never used.
- **Why:** with a Keycloak session the redirect comes straight back, in well under a second; refresh tokens renew without any frame. The policy stays as strict as it was.
- **Alternatives:** allow `frame-src` Keycloak and `frame-ancestors 'self'` for a silent callback page (two holes in the policy and a second entry point for one shortcut); keep the sign-in in `localStorage` to share it between tabs (a token readable by every tab and kept after the browser closes).
- **Consequences:** each new tab makes one round trip to Keycloak.

## 2026-12-19 — The Platform page reads its links from homelab-infra
- **Context:** 3.0 removed the Tool UIs page, which linked to `<server>:<port>` addresses of the old design. Nothing replaced it.
- **Decision:** a Platform page lists `PORTAL_LINKS`, a JSON list homelab-infra sets on the app and nginx serves as `/platform.json`; links can be admins-only.
- **Why:** homelab-infra owns the addresses (the tailnet, which UIs exist); a new UI is one line there, with no homelab-ui release.
- **Alternatives:** a list compiled into the app (a release per address change, and the tailnet name in the code); building addresses from the page's own host (implicit, and wrong on `localhost`).
- **Consequences:** the value is served as written (as a file since 2026-12-24).

## 2026-12-17 — 3.0: the portal of the rebuilt homelab
- **Decision:** homelab-ui signs in with Keycloak itself (`oidc-client-ts`, public client `portal`, PKCE) and calls each app with a Bearer token; each app checks the token and its role. Preferences and issues move to portal-service; conversations are read from each agent. The operator pages — Status, Dashboards, Metrics, Logs, Traces, Kafka, Pipeline, Models, Tools, Tool UIs, Kubernetes, Map, People, Account — are removed.
- **Why:** the rebuilt homelab has no gateway that signs users in and forwards headers: every app is a resource server behind the portal Ingress. The operator pages re-implemented Grafana, Kafka UI and Keycloak's consoles, each with its own proxy route and its own permissions; Grafana, Argo CD and Keycloak, on their own names with their own sign-in, now do that work, and the portal keeps what the family uses.
- **Consequences:** a page is opened by a realm role from the apps registry; adding an account or a role is done in Keycloak ([[Homelab UI - Give someone a page]]). The page notes of the removed pages are gone; their pictures went with them.

## 2026-12-11 — The page draws cards from the service's catalog
- **Context:** the page knew every block kind (labels, forms, defaults, ports), so a new kind meant a change in homelab-ui and in the backend, released together.
- **Decision:** the page reads `GET /v1/cards` once (`CardCatalogStore`) and builds the palette, the inspector's fields (`app-card-field` per field type) and the Rete ports from it. Tasks and Tasks page are gone: a workflow's Trigger card says manual or schedule, and the Workflows page lists, runs, pauses, archives and deletes them. Admin reuses the same table without Edit and Run now ([[Tasker decisions]]).
- **Why:** one source of truth for what a card is; a new kind ships from tasker-service alone.
- **Alternatives:** generate TypeScript types from the OpenAPI document (still a UI release per kind); keep the kinds hard-coded.
- **Consequences:** an unknown field type falls back to a text input; the page waits for the catalog before drawing the canvas.

## 2026-12-08 — Tasker runs on the server; the page edits and follows
- **Updated (2026-12-11):** tasker-service replaces tasker-api and tasker-executor; runs start with `POST /v1/workflows/{id}/runs` or `POST /v1/runs` (draft); the Tasks tab became Workflows.
- **Context:** Tasker ran graphs in the browser: a run died with the tab, nothing could be scheduled, HTTP blocks reached only what the browser reached, and a Notification or Agent block would have needed the browser to hold credentials it shouldn't.
- **Decision:** the page sends the graph to tasker-api (`POST /v1/tasks`) and follows the run (`GET /v1/runs/{id}` every 1.5 s, up to 20 minutes) through `RunLauncher`; Tasks, Events and Admin tabs list tasks, schedules, runs and notifications. Code blocks become Python, run in tasker-executor's sandbox. The browser engine (`graph-execution.ts`, the runners, `BlockExecutor`) is gone ([[Tasker decisions]]).
- **Why:** runs outlive the tab, schedules exist, and the browser holds no more than the user's session.
- **Alternatives:** keep the browser engine and add a server one for schedules (two engines that drift); Server-Sent Events for progress (a second long-lived connection per page for something a 1.5 s poll does well).
- **Consequences:** a workflow saved with JavaScript code blocks must be rewritten in Python; a run's progress comes from tasker-api, not Kafka.

## 2026-11-20 — A fixed-position backdrop doesn't stop a phone from scrolling the page behind it
- **Context:** on a real phone, a touch-drag over an open modal (Kitchen's ingredient macro editor, the full ingredient card), the search palette, Settings, the assistant's mobile assistant-picker sheet, or the Map's mobile service-detail sheet all kept scrolling the *page underneath* — reported as "not ergonomic." Every one of these is a `position: fixed; inset: 0` backdrop, which blocks clicks but does **not** reliably stop touch-scroll from reaching the real scrolling element behind it on mobile Safari/Chrome — especially here, where mobile relies on the *document itself* scrolling (`layout.scss`'s `overflow-y: visible` on `max-width: 767px`, [[Homelab UI decisions]] 2026-11-18) rather than a contained `overflow: auto` region, which is exactly the shape of container that normally traps touch-scroll on its own (the 2026-11-18 entry below explains why mobile scrolls the document itself).
- **Decision:** `shared/ui/scroll-lock/` — a small refcounted `ScrollLockService` (`lock()`/`unlock()`) plus a `ScrollLockDirective` (`appScrollLock`, locks in `ngOnInit`, unlocks in `ngOnDestroy`) that pins `document.body` with `position: fixed; top: -<scrollY>px` (not just `overflow: hidden`, which doesn't fully stop iOS rubber-banding on its own) and restores the exact scroll position on release. Added to every `@if`-gated backdrop's own element, so its lifecycle **is** the lock's lifecycle — no explicit open/close wiring needed per modal. The one exception is the Map's mobile service-detail sheet, which has no separate backdrop element (a CSS class toggles `position: fixed` on the panel itself); `map-page.ts` locks directly in an `effect()` keyed to `store.selected()`, gated on `window.innerWidth`, so desktop (where the same panel is just a calm inline sidebar) is never touched.
- **Why:** refcounted rather than a single boolean, since nothing stops two of these from being open at once today (e.g. opening Settings while the search palette is open) — the second lock must not have the first's unlock release the page early.
- **Consequences:** any new modal just needs `appScrollLock` on its backdrop element; a non-backdrop overlay (toggled by a class, not `@if`) needs the manual `effect()` pattern instead, as `map-page.ts` shows.

## 2026-11-18 — A 401 means "sign in again," not "you're signed out" — so the redirect is guarded
- **Context:** an admin-gated API route (Issues' `GET /reports`) returns 401 from oauth2-proxy's `allowed_groups` forward_auth check both when the session is genuinely gone *and* when it's valid but lacks the role. `GatewayApi` couldn't tell those apart and bounced to `/oauth2/sign_in` either way; when it was really the role case, oauth2-proxy's own session was still fine, so it bounced straight back to the same page, which hit the same 401, which redirected again — an infinite reload loop, reported from a real phone.
- **Decision:** `GatewaySession.signIn()` records when it redirects (`sessionStorage`) and refuses to redirect again within 10s of its own last attempt, returning `false` instead; `GatewayApi` only shows "Signing in again…" when a redirect actually happened, otherwise a message that says to try reloading. The marker clears on the next successful `/oauth2/userinfo` load.
- **Why:** the two causes are indistinguishable from the HTTP status alone, so the fix is to stop the *loop*, not to try to guess which one it was.
- **Alternatives:** telling 401 apart by response body (oauth2-proxy's forward_auth response isn't under this app's control to annotate); never auto-redirecting on 401 (breaks the common, legitimate "cookie actually expired" case).
- **Consequences:** any future admin-gated route hit by a non-admin fails the same safe way — one bounce, then a visible error — instead of wedging the tab in a reload loop.

## 2026-11-18 — `overflow: visible` on mobile was clipping nothing and un-clipping everything
- **Context:** on a real phone, the whole app rendered zoomed out and undersized, with content running past the screen edge — reported as "the page zooms out" when tapping things that caused a reflow (e.g. the Kitchen version stepper).
- **Decision:** `shell/layout/layout.scss`'s mobile rule (`@media max-width:767px`) changes `.layout` from `overflow: hidden` to `overflow-x: hidden; overflow-y: visible` instead of a blanket `overflow: visible`.
- **Why:** the assistant drawer sits off-canvas via `position: absolute; right:0; transform: translateX(100%)` — on desktop `.layout`'s `overflow: hidden` clips it clean off-screen, but the mobile override (added so the page's *height* isn't clipped, letting the document itself scroll) accidentally un-clipped the *horizontal* overflow too, so the hidden drawer's full width counted toward the page's scrollable area. Mobile Safari/Chrome then render the whole layout viewport at that inflated width, shrunk to fit the real screen — which is what "zoomed out" actually was. `overflow-x`/`overflow-y` split keeps the vertical intent without the horizontal side effect.
- **Consequences:** any future off-canvas panel (absolute/fixed + translated out of view) is safe under `.layout` on mobile without needing its own clipping; a global phone-width check (`document.documentElement.scrollWidth === window.innerWidth`) is a fast way to catch a regression of this kind on any page.

## 2026-11-18 — Every `<input>`/`<select>`/`<textarea>` is floored at 16px on touch devices
- **Decision:** `styles.scss` adds, under `@media (pointer: coarse)`: `input, select, textarea { font-size: max(16px, 1em) !important; }`.
- **Why:** the body's base font is 14px, and several feature-local styles sized inputs even smaller in `rem` (e.g. the kitchen ingredient row's name field computed to ~12px) — iOS Safari auto-zooms the whole page on focusing any input under 16px, which is indistinguishable from "the page jumps when I tap a field" until you check computed styles on a real device. `max(16px, 1em)` floors it without shrinking anything intentionally set larger.
- **Alternatives:** hunting down and raising every feature's own input font-size (same fix repeated per component, easy to miss one); `!important` was chosen deliberately here — normal cascade order would have component-scoped class selectors win over this global type-selector rule, so without it the floor wouldn't apply where it's actually needed.

## 2026-11-18 — The global toolbar is gone; the assistant toggle floats
- **Context:** the sticky top bar on every page had shrunk to three things: the ⌘K search field, the "ask about this page" assistant toggle, and (on the one page that uses it) a page-settings gear — a whole reserved row for at most two small icons.
- **Decision:** the bar itself is gone. Search moved into the sidebar as a `Search` nav item, right above Center (opens the same command palette). The assistant toggle is now a small floating button, fixed bottom-right on every page, hidden under 768px like the bar was. The page-settings gear — used only by the Assistant/Chat page — moved into that page's own local header, next to its agent picker, reusing the same `LayoutStore.togglePanel()`/`hoverPanel()` it always called.
- **Why:** a dedicated top row for one or two icons wastes vertical space on every page; neither icon was actually page-specific chrome (search is global, the assistant toggle already worked the same everywhere) except the gear, which only one page ever used.
- **Alternatives:** keeping the bar just for the assistant icon (the row survives for one icon); making every page own a local "page actions" slot (over-engineered for something only one page needs).
- **Consequences:** the `Toolbar` component is deleted; `PageChromeStore.rightPanel()` still exists but nothing renders its toggle globally anymore — a future page that wants a right panel must put its own open button in its own header, the way the Assistant page now does.

## 2026-11-18 — A `Life` feature category and nav section
- **Decision:** `FEATURE_CATEGORIES` gets a `Life` entry alongside Platform/AI/Automation/Observability/Streaming, and `NAV_SECTIONS` a matching `Life` section (`navSection()` routes it there instead of falling through to `Operate`). Kitchen is its first member.
- **Why:** `Operate` was already Platform + AI + Streaming + anything else lumped together (Status, Kubernetes, Models, Tools, Kafka…) — infrastructure you operate. A recipe app isn't that; giving it nowhere to go but `Operate` would have buried it among unrelated tools.
- **Alternatives:** putting Kitchen under `Operate` anyway (what actually happened at first, until it was pointed out); a fifth generic "Other" section (says nothing about what's in it).
- **Consequences:** `NAV_SECTIONS` now has four entries instead of three; a future non-infrastructure, non-AI, non-automation page has a section that fits it.

## 2026-11-18 — Kitchen's theme derives from the app's own CSS variables, not a hardcoded palette
- **Decision:** the Kitchen page was built to match a provided design pixel-for-pixel (parchment background, saffron/terracotta/sage accents, Inter/JetBrains Mono) — but every `--k-*` token in `kitchen-theme.scss` is defined as `var(--surface)`, `var(--text)`, `var(--hue-amber)`, `var(--hue-orange)`, `var(--hue-green)`… from the app's own theme system, never a literal hex value.
- **Why:** so it follows whichever of the app's nine themes (and light/dark) the person picked, the same as every other page, instead of always rendering light regardless of appearance settings — verified against the `navy` (dark) and `forest` themes.
- **Alternatives:** the literal hex palette from the design as given (pixel-exact in light mode, but always light — illegible or jarring in dark theme); a Kitchen-specific dark-mode override block (double the palette to maintain, and still wrong for the other seven themes).
- **Consequences:** Kitchen's colours shift with every theme, including non-light/dark ones like `wizarding` or `dragon`; a future page that wants the same "distinct but on-theme" look should alias its own tokens onto `--surface`/`--text`/`--hue-*` the same way rather than hardcoding.

## 2026-11-16 — Draft 5 · Briefing replaces the Draft 2 build
- **Decision:** a calm desktop app that adapts down: a receding sidebar (Today, Assistant, Map, pages in Observe / Operate / Automate), a tab bar on the phone, one ⌘K field to find or ask, Today written as a briefing, conversations each tied to an agent, plans as a card in the conversation, People as list and detail, and an interactive Map of the cluster. Navy, Light and Contrast themes (Geist, Geist Mono for addresses), density by pointer.
- **Why:** the Draft 2 build promoted the agents four times on one screen, repeated the navigation on Home and stretched phone cards across a desktop ([[2026-11-16 Homelab UI Briefing design]]).
- **Alternatives:** polishing Draft 2 (the structure was the problem, not the colours).
- **Consequences:** the access model, guards, People API, theme pipeline and agent streaming stay; the rail, the colourful Home, the Ask bar and the five-theme set are gone; old saved conversations are read and kept.

## 2026-11-15 — Draft 2 · Bright, five themes, one role per page
- **Decision:** homelab-ui becomes an app for everyone at home in the Draft 2 · Bright design: Home shows only the pages a person was given, assistants as full-colour cards, one Ask bar; an app rail on iPad and computer, none on a phone. Access is a Keycloak realm role per page (`agent:kitchen`, `app:tasker`, `page:metrics`…) read from the `role:<name>` groups oauth2-proxy already sends; `admin` opens everything. Admins manage people in the UI through `/api/people` (Keycloak's admin API with their own token). Five themes (Bright, Midnight, Sand, Pastel, Contrast) or "Match my device", saved on the person's account.
- **Why:** family members need a simple app with only their pages, on their iPhone; one role per page needs no new service, and the gateway can enforce the same roles ([[Homelab decisions]]).
- **Alternatives:** groups per profile only (coarser: one profile can't give a single extra page); a people service of our own (one more backend to run and secure); themes per device (Dora would pick hers again on each device).
- **Consequences:** a new page needs an `access` id, a route guard, a line in `pages.txt` and gateway rules ([[Homelab UI - Give someone a page]]); new accounts get a temporary password shown once, since there is no email server for set-up links; theme tokens are generated by `scripts/themes.mjs`, which refuses text under 4.5:1.

## 2026-11-15 — Pick the agent, listed by the supervisor
- **Decision:** the Agent page's settings get an **Agent** list, filled from the supervisor's `GET /v1/agents`; each message goes to the chosen agent at `/api/agents/<name>/v1/api2a` (the supervisor stays at `/api/agent`). The choice is remembered with the model, and Tasker's code blocks use it.
- **Why:** you can always ask the supervisor, and still talk to one agent directly when you know which one you want ([[Agent runtime agents]]).
- **Alternatives:** a list of agents in the UI's own config (one more place to update for each new agent).
- **Consequences:** in direct mode (development), only the agent on the configured port answers; the other agents are reached through the gateway.

## 2026-11-07 — Rebuild every tool UI natively, not in iframes
- **Context:** one control center for Grafana, Prometheus, Loki, Tempo, Kafka UI, Alloy, llama-swap, the toolbox, Keycloak's account, Kubernetes.
- **Decision:** a page per tool, calling the tool's API through allow-listed gateway routes; the tools' own UIs stay reachable (Tool UIs page).
- **Why:** iframes can't share the theme, the layout or the assistant; native pages can.
- **Alternatives:** iframes (fast to build, foreign look, cookie and framing headaches); links only.
- **Consequences:** more code per tool; each API used must have a gateway route ([[Homelab decisions]]).

## 2026-11-07 — The assistant beside every page, one conversation
- **Decision:** a drawer on every page but `/agent`, sharing the root `AgentStore`, lazy-loaded through `ASSISTANT_PANEL`.
- **Why:** ask about what you're looking at; carry on on the Agent page.
- **Alternatives:** a separate conversation per page (loses context).

## 2026-11 — Kubernetes page with full admin rights
- **Decision:** a homelab-ui page on `/api/kube` (kube-api, cluster-admin) for accounts with the `admin` role; Headlamp added later for the rest.
- **Why:** day-to-day actions (scale, restart, logs, shell, YAML) in the same UI.

## Feature-first, layered, zoneless
- **Decision:** Angular standalone components, signals, zoneless change detection; features own their layers; the shell knows only the feature contract.
- **Why:** pages stay independent; adding one never edits the shell; signals make state explicit and cheap.
- **Alternatives:** NgModules and zone.js (older Angular); a state library (NgRx) — heavier than needed for page-local stores.

## Tasker stores in PostgreSQL through PostgREST
> [!note] Superseded on 2026-12-08: Tasker has its own service now (entry above).
- **Decision:** no backend of its own; PostgREST with row-level security.
- **Why:** per-account data enforced in the database; no server code to maintain.
- **Alternatives:** a small API service; browser storage only (lost on another device).
