---
type: path
track: Tours
time: ~5 h
projects: ["[[Homelab UI]]"]
tags: [path, tour]
updated: 2026-12-20
---

# Path - Tour of Homelab UI

> **Goal:** know homelab-ui end to end — every page and what it calls, how it signs you in, how the code is organised, how state and streaming work, how it ships — and the principles it's built on.
> **Time:** ~5 h. **Before:** [[Path - Tour of the homelab]] helps. **Then:** [[Path - Tour of the agent runtime]] · [[Path - The frontend]]. **All paths:** [[Paths]]

How each lesson works: **Learn** → **Do** (👀 looks, ✋ changes) → **Check** → **You can now**.

## 1. What it is, and why · ~45 min

### Learn
**Definitions**
- **Single-page application (SPA)** — one HTML page plus JavaScript that swaps views in the browser and fetches data from APIs ([[Single-page application]]).
- **Portal** — homelab-ui at `https://homelab.<tailnet>/`, with each app's API on the same origin at `/api/<app>`.
- **Assistant drawer** — the agent beside every page, sharing its conversation with the Assistant page.
- **Tasker** — a canvas of cards from tasker-service's catalog, run on the server by tasker-service; Workflows lists and controls them, Events follows the runs and notifications ([[Tasker]]).

**How it works**
homelab-ui is one static app served by unprivileged nginx in a pod. The portal Ingress sends `/` to it and `/api/<app>` to each app, so the browser only ever talks to one HTTPS origin. It signs you in with Keycloak itself and sends your access token to every app; each app checks the token and its role ([[Homelab gateway and sign-in]]).

![[Homelab - What happens when you use the portal.excalidraw]]

**Example from our projects** — the pages and what they call:
| Page | Route | Calls |
|---|---|---|
| Center, Today | `/`, `/today` | nothing of their own: what the other features already know |
| Assistant, drawer | `/assistant`, `/assistant/:id` | `/api/agents/<name>/v1/api2a` (stream), `/v1/conversations`, `/v1/models` |
| Agents | `/agents` | `/api/agents/supervisor/v1/agents`, then each agent's `/v1/activity` and readiness |
| Tasker | `/tasker`, `/tasker/workflows`, `/tasker/events`, `/tasker/admin` | `/api/tasker/v1/…`, `/api/notifications/v1/notifications` |
| Kitchen | `/kitchen`, `/kitchen/recipes`, `/kitchen/ingredients` | `/api/kitchen/v1/recipes`, `/v1/ingredients`, `/v1/products` |
| Issues | `/issues` | `/api/portal/v1/issues` |
| Platform | `/platform` | `/platform.json`, from nginx |
| Appearance and every page | `/appearance` | `/api/portal/v1/me/preferences` |

**Common mistake** — looking for the homelab's health here. Since 3.0 the operator pages are gone: Grafana, Headlamp, Prometheus and the other platform UIs do that better, and the Platform page opens them ([[Homelab UI decisions]]).

### Do
👀 Visit every page from the sidebar once; open the assistant drawer on the Kitchen page and ask for a recipe idea.

### Check
1. Why did 3.0 drop the operator pages (Logs, Metrics, Kubernetes…)?
> [!success]- Answer
> Each rebuilt a tool that already exists, and each needed a gateway to proxy that tool's API. Grafana, Headlamp and the consoles sign in with Keycloak themselves; the portal keeps what's the homelab's own: the agents, Tasker, Kitchen, Issues ([[Homelab UI decisions]]).

**You can now:** say what every page shows and which API it calls.

## 2. Every page, what it's for · ~45 min

### Learn
**Definitions**
- **Route** — the path after the domain that picks the page (`/kitchen`); each route lazy-loads one *feature* folder (`src/app/features/kitchen/`).
- **Role** — a realm role in the access token (`app:tasker`, `agent:<name>`); a route's guard and each app check it.
- **`homelab-admins`** — the group that opens every page and the admin actions (Tasker Admin, closing issues, the admin-only Platform cards).

**How it works**
The pages fall into groups by the question they answer:
```text
Where do I go?           Center · Today · ⌘K
Do it for me             Assistant · Agents
Repeat it without me     Tasker (Workflows, Events, Admin)
Life                     Kitchen (Recipes, Ingredients)
Something's wrong        Issues
The tools behind it      Platform
Me                       Appearance
```
Each page has its own note: [[Homelab UI pages]].

**Example from our projects** — a route opens only with its role (`app.routes.ts`, excerpt):
```ts
{
  path: 'tasker/admin',
  canMatch: [requireAccess('app:tasker'), requireAdmin],
  loadComponent: () =>
    import('./features/tasker/pages/admin-page/admin-page').then((m) => m.TaskerAdminPage),
},
```
`requireAccess` asks `AccessStore.can()`: an admin can do everything, anyone else needs the role in the token. A refused route sends you to `/`.

**Common mistake** — trusting the guard for security. It only hides a page: tasker-service checks `app:tasker` on every call, whatever the browser does.

### Do
1. 👀 The first tour at the end of [[Homelab UI pages]].
2. 👀 Sign in once as a member of `homelab-users`: Tasker Admin and most Platform cards are gone.

### Check
1. A `homelab-users` account types `/tasker/admin` in the address bar. What happens, and what if they call the admin API with curl?
> [!success]- Answer
> The guard sends them to `/`. With curl, tasker-service answers `403`: the token has no admin group.

**You can now:** pick the right page for any question, and know who sees it.

## 3. Signing in, and calling an app · ~1 h

### Learn
**Definitions**
- **Authorization code flow with PKCE** — the browser goes to Keycloak, comes back with a code, and trades it for tokens with a secret it made itself ([[OAuth 2.0 and OpenID Connect]]).
- **Access token** — a short-lived JWT the app checks: issuer, audience `homelab-api`, expiry, roles ([[Access tokens and resource servers]]).
- **`HomelabApi`** — the one client every feature's API service uses.

**How it works**
At start, the app reads `/config.json` (issuer and client id, written by nginx from the chart's environment), then `OidcSession.load()`: back from Keycloak it completes the sign-in, otherwise it reuses the stored session or sends you to Keycloak. `oidc-client-ts` renews the token in the background. `HomelabApi.send()` adds `Authorization: Bearer <token>` and a timeout, and turns `401` into "Your session has ended".

**Example from our projects** — `shared/infrastructure/homelab-api.ts` (excerpt):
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
2. `signalOf` combines a 15 s timeout with the caller's abort signal; the agent's stream passes `timeoutMs: null`.
3. A `401` opens the *session expired* dialog instead of leaving a broken page.

**Common mistake** — keeping the token in `localStorage` "to survive a reload". `oidc-client-ts` keeps it in the tab's session storage; a script injected into the page could read either, so the real defence is a strict page and short-lived tokens.

### Do
👀 Browser devtools → Network on the Kitchen page: each `/api/kitchen/…` call, its status, and `Authorization: Bearer` in the request headers. Paste the token into a JWT decoder you run locally: `aud`, `realm_access.roles`, `groups`, `exp`.

### Check
1. Why can a page on another site not call `/api/tasker` with your rights?
> [!success]- Answer
> The rights are in the token, not in a cookie. The browser never adds it by itself, and the other site can't read this origin's storage.

**You can now:** explain how the portal signs you in and talks to each app.

## 4. How the code is organised · ~1 h

### Learn
**Definitions**
- **Standalone component** — an Angular component listing its own imports, no NgModule.
- **Lazy route** — `loadComponent: () => import(...)`: the page's code is downloaded on first visit.
- **InjectionToken / multi provider** — a DI key; with `multi: true`, many providers add to one array ([[Dependency injection]]).
- **Feature-first** — one folder per area with its own layers; features don't reach into each other's internals ([[Feature-first architecture]]).

**How it works**
```text
app.config.ts  — lists every feature: provideXxxFeature()
shell/         — layout, sidebar, Center, drawer, ⌘K; knows the HomelabFeature contract, never a feature
features/<x>/  — domain · application · infrastructure · components/pages · <x>.feature.ts
shared/        — HomelabApi, OidcSession, preferences, UI pieces
```
The sidebar and Center inject `HOMELAB_FEATURES` and get every registered feature, filtered by `AccessStore` — so adding a page never edits the shell.

**Example from our projects** — Tasker registers itself and its adapters (`features/tasker/tasker.feature.ts`, excerpt):
```ts
provideHomelabFeature(() => ({
  id: 'tasker',
  hue: 'purple',
  access: 'app:tasker',
  label: 'Tasker',
  description: 'Build workflows by connecting cards, run them on a schedule.',
  category: 'Automation',
  entry: { kind: 'page', path: '/tasker' },
})),
{ provide: WORKFLOW_REPOSITORY, useExisting: TaskerApiWorkflowRepository },
```
The store depends on `WORKFLOW_REPOSITORY`, a port; the API class is the adapter, swapped for a fake in tests ([[Hexagonal architecture]]).

**Common mistake** — a feature importing another feature's store "just once". The rule then erodes; what two features need belongs in `shared/`. Today reads `AgentStore`'s public signals, and that's the one place a feature reads another.

### Do
👀 Open `app.config.ts`, `shell/application/homelab-features.ts`, `shell/domain/homelab-feature.ts`, then `features/platform/`, the smallest feature.

### Check
1. You add a page. Which files outside its own feature folder change?
> [!success]- Answer
> `app.routes.ts` (its lazy route, with its guard) and `app.config.ts` (its `provideXxxFeature()`). The shell doesn't change. Recipe: [[Homelab UI - Add a page]].

**You can now:** find the code behind any page. Deep dive: [[Homelab UI structure]].

## 5. State and streaming · ~1 h

### Learn
**Definitions**
- **Signal** — a value that tracks who reads it; `computed` derives from signals; `effect` runs side effects on change ([[Signals]]).
- **Store** — a root-provided class holding a feature's signals and actions (`AgentStore`).
- **Server-sent events** — a long HTTP response carrying `event:`/`data:` frames ([[Server-sent events]]).
- **Async generator** — `async function*` that `yield`s values over time; consumed with `for await`.

**How it works**
The Assistant page and the drawer inject the same `AgentStore`. Sending a message calls `AgentApiService.stream()`, which POSTs to `/api/agents/<name>/v1/api2a`, reads the response body chunk by chunk, splits frames on blank lines, and yields events; the store updates its signals per event; the templates re-render only what changed.

**Example from our projects** — `features/agent/infrastructure/api/agent-api.service.ts` (excerpt):
```ts
const reader = response.body.getReader();
const decoder = new TextDecoder();
let buffer = '';
while (true) {
  const { done, value } = await reader.read();
  if (done) break;
  buffer += decoder.decode(value, { stream: true });
  let boundary = buffer.indexOf('\n\n');
  while (boundary !== -1) {
    const frame = buffer.slice(0, boundary);
    buffer = buffer.slice(boundary + 2);
    const event = parseFrame(frame);
    if (event) yield event;
    boundary = buffer.indexOf('\n\n');
  }
}
```
1. Chunks don't align with frames — the buffer keeps the incomplete tail for the next read.
2. `decode(…, { stream: true })` keeps multi-byte characters split across chunks intact.
3. `parseFrame` reads `event:` and `data:` lines and ignores the rest — including the agent's `: heartbeat` comments.

And in `AgentStore`:
```ts
readonly canSend = computed(
  () => this.draft().trim().length > 0 && !this.isStreaming() && this.modelName() !== '',
);
```

**Common mistake** — using `EventSource` for the agent: it only does GET, can't send the `Authorization` header, and the agent's stream is a POST with a JSON body.

### Do
👀 Open the Assistant page and the drawer side by side and send a message: the same conversation streams in both. Reload: it comes back from the agent's `/v1/conversations`.

### Check
1. Follow one agent answer from the server to the screen.
> [!success]- Answer
> `stream()` POSTs with the token, reads the body, splits frames, yields `StreamEvent`s; `AgentStore` handles each (`status` → progress, `token` → append, `final` → replace and keep metadata, `complete` → stop); templates reading those signals update.

**You can now:** explain how the agent's answer appears word by word. Deep dives: [[Homelab UI state and streaming]] · [[Homelab UI Tasker]].

## 6. How it ships, and the principles inside · ~30 min

### Learn
**How it works**
`ng build` makes static files; the Dockerfile builds them once on the builder's own CPU, then copies them into an unprivileged nginx image for amd64 and arm64. nginx answers `/config.json` and `/platform.json` from the chart's environment. A tag on main publishes image and chart and deploys itself through homelab-infra's promote workflow ([[Homelab UI delivery]], [[Homelab - Release an app]]).

| Principle | Concept | Where it lives here | Go deep |
|---|---|---|---|
| Single-page app on one origin | [[Single-page application]] | nginx image, `/api/<app>` on the same origin | [[Path - The frontend]] |
| Sign-in in the browser | [[OAuth 2.0 and OpenID Connect]] | `OidcSession`, public client `portal`, PKCE | [[Path - The front door]] |
| Tokens checked by each app | [[Access tokens and resource servers]] | `HomelabApi`, each app's `BearerTokenMiddleware` | [[Path - The front door]] |
| Components, DI, lazy routes | [[Angular]], [[Dependency injection]] | `app.config.ts`, `app.routes.ts`, `HOMELAB_FEATURES` | [[Path - The frontend]] |
| Reactive state | [[Signals]] | `AgentStore`, `PreferencesStore` | [[Path - The frontend]] |
| Feature-first layering | [[Feature-first architecture]] | `features/<page>/{domain,application,infrastructure,pages}` | [[Path - Design that lasts]] |
| Ports and adapters on the frontend | [[Hexagonal architecture]] | Tasker's repositories and `CanvasEngine` | [[Path - Design that lasts]] |
| Streaming over HTTP | [[Server-sent events]] | `agent-api.service.ts` | [[Path - Serving HTTP well]] |
| Multi-platform images | [[Container image]] | `devops/docker/Dockerfile` | [[Path - Shipping changes]] |

### Do
👀 Skim [[Homelab UI guides]]; in the repository, `make check`.

**Milestone:** you can explain any page — what it calls, how it signs in, how its state flows, where its code is, how it reaches the server.
