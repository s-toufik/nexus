---
type: path
track: Tours
time: ~5 h
projects: ["[[Homelab UI]]"]
tags: [path, tour]
updated: 2026-12-24
---

# Path - Tour of Homelab UI

> **Goal:** know the homelab's UIs end to end — the portal, Tasker, Kitchen and the chat, every page and what it calls, how they sign you in, how the code is organised, how state flows, how the chat streams, how it ships — and the principles they're built on.
> **Time:** ~5 h. **Before:** [[Path - Tour of the homelab]] helps. **Then:** [[Path - Tour of the agent runtime]] · [[Path - The frontend]]. **All paths:** [[Paths]]

How each lesson works: **Learn** → **Do** (👀 looks, ✋ changes) → **Check** → **You can now**.

## 1. What it is, and why · ~45 min

### Learn
**Definitions**
- **Single-page application (SPA)** — one HTML page plus JavaScript that swaps views in the browser and fetches data from APIs ([[Single-page application]]).
- **Portal** — homelab-ui at `https://homelab.<tailnet>/`: Center, Today, Platform, Map, Appearance.
- **App** — Tasker at `/tasker/` and Kitchen at `/kitchen/`: built from the same workspace, served by the same image, with their own sidebar.
- **Chat** — Open WebUI at `https://chat.<tailnet>`, talking to the agents through chat-bridge ([[Homelab UI chat]]).

**How it works**
homelab-ui is one nginx image holding three static apps. The portal Ingress sends `/` to it and `/api/<app>` to each backend, so the browser only ever talks to one HTTPS origin. Each app signs you in with Keycloak and sends your access token to every backend; each backend checks the token and its role ([[Homelab gateway and sign-in]]). The chat is a separate UI on its own address that passes your token on, through chat-bridge, to the agents.

![[Homelab - Portal split and Open WebUI.excalidraw]]

**Example from our projects** — the pages and what they call:
| Page | Address | Calls |
|---|---|---|
| Center, Today | `/`, `/today` | nothing of their own: the pages and the apps |
| Platform | `/platform` | `/platform.json` (from `PORTAL_LINKS`) |
| Map | `/map` | `/map.json` (from `PORTAL_MAP`) |
| Appearance, in every app | `/appearance` | `/api/portal/v1/me/preferences` |
| Tasker | `/tasker/`, `/tasker/workflows`, `/tasker/events`, `/tasker/admin` | `/api/tasker/v1/…`, `/api/notifications/v1/notifications` |
| Kitchen | `/kitchen/`, `/kitchen/recipes`, `/kitchen/ingredients` | `/api/kitchen/v1/recipes`, `/v1/ingredients`, `/v1/products` |
| Chat | `https://chat.<tailnet>` | Open WebUI → chat-bridge `/v1/chat/completions` → `/api/agents/<name>/v1/api2a` |

**Common mistake** — looking for the homelab's health here. The operator pages went in 3.0: Grafana, Headlamp, Prometheus and the other platform UIs do that better, and the Platform page opens them ([[Homelab UI decisions]]).

### Do
👀 Visit every page of the portal from the sidebar once, then open Tasker and Kitchen from **Apps**, then the chat.

### Check
1. Why is the chat Open WebUI and not a page of homelab-ui?
> [!success]- Answer
> A chat interface people enjoy — history, markdown, code blocks, thinking, phone layout — is a product of its own. Open WebUI keeps improving it; chat-bridge makes the agents look like the API it speaks, so neither the agents nor homelab-ui had to grow a chat ([[Homelab UI decisions]]).

**You can now:** say what every page shows and which API it calls.

## 2. Every page, what it's for · ~45 min

### Learn
**Definitions**
- **Route** — the path that picks the page (`/tasker/events`); each route lazy-loads one *feature* folder (`projects/tasker/src/app/features/tasker/`).
- **Role** — a realm role in the access token (`app:tasker`, `agent:<name>`); an app's routes and each backend check it.
- **`homelab-admins`** — the group that opens every page and the admin actions (Tasker Admin, the admin-only Platform cards, Open WebUI's admin panel).

**How it works**
The pages fall into groups by the question they answer:
```text
Where do I go?           Center · Today · ⌘K
Do it for me             Chat (Open WebUI)
Repeat it without me     Tasker (Editor, Workflows, Events, Admin)
Life                     Kitchen (Atelier, Recipes, Ingredients)
The tools behind it      Platform — and each tool's Issues
How it fits together     Map
Me                       Appearance
```
Each page has its own note: [[Homelab UI pages]].

**Example from our projects** — Tasker's routes open only with its role (`projects/tasker/src/app/app.routes.ts`, excerpt):
```ts
{
  path: '',
  canMatch: [requireAccess(TASKER_ACCESS)],
  children: [
    { path: '', pathMatch: 'full', loadComponent: () => import('./features/tasker/pages/tasker-page/tasker-page').then((m) => m.TaskerPage) },
    { path: 'admin', canMatch: [requireAdmin], loadComponent: () => import('./features/tasker/pages/admin-page/admin-page').then((m) => m.TaskerAdminPage) },
  ],
},
{
  path: '**',
  data: { access: TASKER_ACCESS },
  loadComponent: () => import('@shell/no-access/no-access').then((m) => m.NoAccess),
},
```
`requireAccess` returns `true` or `false`: an admin can do everything, anyone else needs the role in the token. Without it, the router falls through to the last route, which says which role opens Tasker.

**Common mistake** — trusting the guard for security. It only hides a page: tasker-service checks `app:tasker` on every call, whatever the browser does.

### Do
1. 👀 The first tour at the end of [[Homelab UI pages]].
2. 👀 Sign in once as a member of `homelab-users`: Tasker Admin and most Platform cards are gone.

### Check
1. An account without `app:tasker` opens `/tasker/workflows`. What does it see, and what if it calls the API with curl?
> [!success]- Answer
> The `''` route doesn't match, so the router reaches `**`: the no-access page names `app:tasker`. With curl, tasker-service answers `403`: the token has no such role.

**You can now:** pick the right page for any question, and know who sees it.

## 3. Signing in, and calling an app · ~1 h

### Learn
**Definitions**
- **Authorization code flow with PKCE** — the browser goes to Keycloak, comes back with a code, and trades it for tokens with a secret it made itself ([[OAuth 2.0 and OpenID Connect]]).
- **Access token** — a short-lived JWT the app checks: issuer, audience `homelab-api`, expiry, roles ([[Access tokens and resource servers]]).
- **`HomelabApi`** — the one client every feature's API service uses.

**How it works**
At start, `startShell` reads `/config.json` (issuer and client id, from the chart's environment), then `provideShell` runs `OidcSession.load()`: back from Keycloak it completes the sign-in, otherwise it reuses the stored session or sends you to Keycloak. `oidc-client-ts` renews the token in the background. `HomelabApi.send()` adds `Authorization: Bearer <token>` and a timeout, and turns `401` into "Your session has ended".

**Example from our projects** — `projects/common/shared/infrastructure/homelab-api.ts` (excerpt):
```ts
const headers: Record<string, string> = {
  Authorization: `Bearer ${await this.session.accessToken()}`,
  Accept: request.accept ?? 'application/json',
};
const response = await fetch(url, { method: request.method ?? 'GET', headers, body, signal: signalOf(request) });
if (response.status === 401) {
  this.session.expired.set(true);
  throw new HomelabApiError(401, 'Your session has ended: sign in again.');
}
```
1. The token is asked for on every call: `accessToken()` renews it if it has expired.
2. `signalOf` combines a 15 s timeout with the caller's abort signal; a call that may take longer passes `timeoutMs: null`.
3. A `401` opens the *session expired* dialog instead of leaving a broken page.

**Common mistake** — keeping the token in `localStorage` "to survive a reload". `oidc-client-ts` keeps it in the tab's session storage; a script injected into the page could read either, so the real defence is a strict page and short-lived tokens.

### Do
👀 Browser devtools → Network on the Kitchen page: each `/api/kitchen/…` call, its status, and `Authorization: Bearer` in the request headers. Paste the token into a JWT decoder you run locally: `aud`, `realm_access.roles`, `groups`, `exp`.

### Check
1. Why can a page on another site not call `/api/tasker` with your rights?
> [!success]- Answer
> The rights are in the token, not in a cookie. The browser never adds it by itself, and the other site can't read this origin's storage.

2. You open `/tasker/` in the same tab after the portal. Does it go to Keycloak?
> [!success]- Answer
> No: the three apps share one origin, so they share the tab's session storage, where the sign-in is kept. A new tab goes to Keycloak and comes straight back while the Keycloak session lasts.

**You can now:** explain how the apps sign you in and talk to each backend.

## 4. How the code is organised · ~1 h

### Learn
**Definitions**
- **Workspace** — one Angular repository with several projects: here a library and three applications.
- **Standalone component** — an Angular component listing its own imports, no NgModule.
- **Lazy route** — `loadComponent: () => import(...)`: the page's code is downloaded on first visit.
- **InjectionToken / multi provider** — a DI key; with `multi: true`, many providers add to one array ([[Dependency injection]]).
- **Feature-first** — one folder per area with its own layers; features don't reach into each other's internals ([[Feature-first architecture]]).

**How it works**
```text
projects/common/   shell (layout, sidebar, ⌘K, Appearance, NoAccess), shared (OidcSession, HomelabApi), styles
projects/portal/   ShellApp PORTAL  · features: center, today, platform, map
projects/tasker/   ShellApp TASKER  · features: tasker, notifications
projects/kitchen/  ShellApp KITCHEN · features: kitchen
```
An app gives the shell a `ShellApp` (its name, its pinned pages, the way back to the portal), its routes and its features. The sidebar and Center inject `HOMELAB_FEATURES` and `APP_SOURCES` and get every registered page and app, filtered by `AccessStore` — so adding a page never edits the shell.

**Example from our projects** — Tasker's whole composition root (`projects/tasker/src/app/app.config.ts`):
```ts
export const appConfig: ApplicationConfig = {
  providers: [provideShell(TASKER), provideRouter(routes), provideTaskerFeature()],
};
```
And inside `provideTaskerFeature()`, the store depends on `WORKFLOW_REPOSITORY`, a port; `TaskerApiWorkflowRepository` is the adapter, swapped for a fake in tests ([[Hexagonal architecture]]).

**Common mistake** — an app importing another app's code "just once". What two apps need belongs in `projects/common`; an app never imports another.

### Do
👀 Open `projects/tasker/src/app/tasker-app.ts`, `app.config.ts`, then `projects/common/shell/application/provide-shell.ts` and `projects/portal/src/app/features/platform/`, the smallest feature.

### Check
1. You add a page to the portal. Which files outside its own feature folder change?
> [!success]- Answer
> `projects/portal/src/app/app.routes.ts` (its lazy route) and `app.config.ts` (its `provideXxxFeature()`). The shell doesn't change. Recipe: [[Homelab UI - Add a page]].
2. Why is the shell a library and not copied into each app?
> [!success]- Answer
> The sign-in, the sidebar, the themes and Appearance must behave the same in every app; one library makes a fix land in all three at the next build, and keeps each app down to its own pages.

**You can now:** find the code behind any page. Deep dive: [[Homelab UI structure]].

## 5. State, and the chat's stream · ~1 h

### Learn
**Definitions**
- **Signal** — a value that tracks who reads it; `computed` derives from signals; `effect` runs side effects on change ([[Signals]]).
- **Store** — a root-provided class holding a feature's signals and actions (`PlatformLinksStore`).
- **Server-sent events** — a long HTTP response carrying `event:`/`data:` frames ([[Server-sent events]]).
- **Async generator** — a function that `yield`s values over time, read with `for await` (TypeScript) or `async for` (Python).

**How it works**
A store holds the raw data in signals and derives the rest with `computed`; the derivation is a pure function in `domain/`, tested on its own. Platform's store reads `/platform.json` once; what the page shows is `matching(visibleGroups(links, isAdmin), query)`.

The chat streams twice. The agent answers chat-bridge with server-sent events (`status`, `progress`, `token`, `final`); chat-bridge reads them as an async generator of reply parts — thinking or text — and its presenter turns each part into an OpenAI chunk, which Open WebUI shows as it comes.

**Example from our projects** — `PlatformLinksStore` (excerpt):
```ts
readonly links = signal<readonly PlatformLink[]>([]);
readonly groups = computed(() => visibleGroups(this.links(), this.access.isAdmin()));
```
And chat-bridge's `CompletionPresenter.frames` (excerpt):
```python
yield self._chunk({"role": ASSISTANT, "content": ""})
async with aclosing(parts) as stream:
    async for part in stream:
        yield self._chunk({DELTA_FIELDS[part.kind]: part.text})
yield self._chunk({}, finish_reason=STOP)
yield DONE
```
1. `DELTA_FIELDS` maps a thinking part to `reasoning_content` and a text part to `content`: Open WebUI folds the first into "Thinking".
2. `aclosing` closes the agent's stream if the browser goes away mid-answer, so the agent call doesn't run on for nobody.
3. `DONE` is the OpenAI stream's last frame, `data: [DONE]`.

**Common mistake** — keeping derived state in its own signal and updating it by hand: it drifts. Keep the raw data in a signal and derive the rest with `computed`.

### Do
1. 👀 On Platform, type in the filter and watch the groups shrink: one `computed`, no event handler of its own.
2. 👀 Run `curl -sN http://127.0.0.1:18006/v1/chat/completions` with a token and `"stream": true` through a port-forward ([[Homelab - Talk with the agents]]): the chunks, the thinking first.

### Check
1. Follow one agent answer from the agent to the screen.
> [!success]- Answer
> The agent streams SSE events; chat-bridge's gateway parses them into agent events, `StreamReply` turns them into reply parts, the presenter writes OpenAI chunks, Open WebUI appends each delta — `reasoning_content` to the thinking, `content` to the answer.

**You can now:** explain how state flows in the apps and how the chat answers word by word. Deep dives: [[Homelab UI state and streaming]] · [[Homelab UI chat]] · [[Homelab UI Tasker]].

## 6. How it ships, and the principles inside · ~30 min

### Learn
**How it works**
`npm run build` makes the static files of the three apps; the Dockerfile builds them once on the builder's own CPU, then copies them into an unprivileged nginx image at `/`, `/tasker/` and `/kitchen/`. At start, `40-portal-files.sh` writes `/config.json`, `/platform.json` and `/map.json` from the chart's environment to `/tmp/portal/`, and nginx serves them as files. A tag on main publishes image and chart and deploys itself through homelab-infra's promote workflow ([[Homelab UI delivery]], [[Homelab - Release an app]]).

| Principle | Concept | Where it lives here | Go deep |
|---|---|---|---|
| Single-page apps on one origin | [[Single-page application]] | one nginx image, three base paths, `/api/<app>` on the same origin | [[Path - The frontend]] |
| Sign-in in the browser | [[OAuth 2.0 and OpenID Connect]] | `OidcSession`, public client `portal`, PKCE | [[Path - The front door]] |
| Tokens checked by each backend | [[Access tokens and resource servers]] | `HomelabApi`, each app's `BearerTokenMiddleware`, chat-bridge passing the token on | [[Path - The front door]] |
| Components, DI, lazy routes | [[Angular]], [[Dependency injection]] | `provideShell`, `app.routes.ts`, `HOMELAB_FEATURES` | [[Path - The frontend]] |
| Reactive state | [[Signals]] | `PreferencesStore`, `PlatformLinksStore`, `ServiceMapStore` | [[Path - The frontend]] |
| Feature-first layering | [[Feature-first architecture]] | `features/<page>/{domain,application,infrastructure,pages}` | [[Path - Design that lasts]] |
| Ports and adapters | [[Hexagonal architecture]] | Tasker's repositories and `CanvasEngine`; chat-bridge's `AgentGateway` | [[Path - Design that lasts]] |
| Streaming over HTTP | [[Server-sent events]], [[OpenAI-compatible API]] | chat-bridge's gateway and presenter | [[Path - Serving HTTP well]] |
| Multi-platform images | [[Container image]] | `devops/docker/Dockerfile` | [[Path - Shipping changes]] |

### Do
👀 Skim [[Homelab UI guides]]; in the repository, `make check`.

**Milestone:** you can explain any page — what it calls, how it signs in, how its state flows, where its code is, how it reaches the server — and how the chat reaches an agent as you.
