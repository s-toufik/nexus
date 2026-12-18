---
type: architecture
project: "[[Homelab UI]]"
order: 2
tags: [homelab-ui, architecture, frontend]
updated: 2026-12-18
---

# Homelab UI state and streaming

> State lives in small **signal stores** (`@Injectable({ providedIn: 'root' })` classes holding signals). Every call to an app goes through one client, `HomelabApi`, which adds the access token and a timeout, and turns `401` into "sign in again". The agent's answer arrives as a **server-sent event stream** read with `fetch`, token by token.

Previous: [[Homelab UI structure]] · Next: [[Homelab UI Tasker]]

**Do it:** [[Homelab UI - Extend a page]]

## Signal stores
`AgentStore` is the model of the chat. It holds `signal`s (`messages`, `draft`, `isStreaming`, `modelName`…) and `computed`s derived from them:
```ts
readonly canSend = computed(() => this.draft().trim().length > 0 && !this.isStreaming() && this.modelName() !== '');
readonly phase = computed<SwarmPhase>(() => { /* idle, thinking, executor, final, error */ });
```
- Templates read signals; Angular updates exactly the parts that depend on what changed — no zone.js, no manual change detection ([[Signals]]).
- `effect(() => this.preferences.write({...}))` saves the agent, model and auto-approve choice whenever they change.
- The **agents** come from the supervisor's `GET /api/agents/supervisor/v1/agents` (`AgentDirectoryService`); `agentPath(name, path)` gives every agent's address, `/api/agents/<name>/…`. `chooseAgent` starts a new conversation and loads that agent's models.
- The **conversations** come from each agent's `/v1/conversations` (`ConversationApiService`): the agent keeps them per account, so they follow you from one device to another.
- Because the store is a root singleton, the **Assistant page and the assistant drawer show one conversation**: they inject the same `AgentStore`.

## One client for every app: `HomelabApi`
Every feature's API service calls `HomelabApi.json()/text()/send()`:
- adds `Authorization: Bearer <access token>`, from `OidcSession.accessToken()` ([[Access tokens and resource servers]]);
- `AbortSignal.timeout(15 s)` combined with the caller's signal (`AbortSignal.any`);
- on `401`: the token is no longer accepted → `OidcSession.expired` shows the "sign in again" banner; on `403`: "You don't have access to this";
- turns error bodies into one readable message (`HomelabApiError`).

`OidcSession` wraps `oidc-client-ts`'s `UserManager`: at start-up it completes the sign-in redirect or signs in silently, keeps the token renewed (`automaticSilentRenew`), and reads the person's username, `groups` and `roles` from the ID token. `isAdmin` is membership of `homelab-admins`; `AccessStore` decides from the roles which pages and agents to show ([[OAuth 2.0 and OpenID Connect]]).

## The agent stream
`POST /api/agents/<name>/v1/api2a` answers `text/event-stream` ([[Server-sent events]]). `EventSource` can't POST, so `AgentApiService.stream()` reads the body itself:
```text
fetch ─► response.body.getReader() ─► TextDecoder ─► buffer
      ─► split on "\n\n" (one frame) ─► "event: …" + "data: {json}" ─► yield StreamEvent
```
It's an `async *` generator: the store does `for await (const event of api.stream(...))` and updates signals per event:
| Event | The store |
|---|---|
| `status` | shows progress ("Formulating a plan") and moves the swarm avatar |
| `token` | appends to the answer being written |
| `final` | replaces it with the full answer and keeps `metadata` (time, tokens, model, tools) |
| `error` | shows the error |
| `complete` | stops streaming |

An `AbortController` cancels the request when you start a new conversation. The agent's `: heartbeat` comments keep proxies from closing quiet streams; the parser ignores lines that aren't `event:` or `data:`.

## Check yourself
1. Why does the assistant drawer show the same conversation as the Assistant page?
> [!success]- Answer
> `AgentStore` is `providedIn: 'root'`: one instance for the whole app. The Assistant page and the drawer inject the same store, so they read the same signals.
2. Why can't `EventSource` be used here, and what replaces it?
> [!success]- Answer
> `EventSource` only makes GET requests, without a body or custom headers, and the agent needs `POST /api/agents/<name>/v1/api2a` with a JSON body and an `Authorization` header. `AgentApiService.stream()` uses `fetch`, reads `response.body` with a reader, and parses the frames in an async generator.
3. Why is a cross-site request forgery no threat to these calls?
> [!success]- Answer
> The apps read who you are from the `Authorization` header, never from a cookie. A page on another site can make your browser send a request, but it can't read the token this origin keeps, so its request arrives without one and gets `401` ([[CSRF]]).

## Go further
- [Angular signals](https://angular.dev/guide/signals).
- [MDN: ReadableStream.getReader](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream/getReader), [AbortSignal.any](https://developer.mozilla.org/en-US/docs/Web/API/AbortSignal/any_static).
