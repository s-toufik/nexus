---
type: architecture
project: "[[Homelab UI]]"
order: 3
tags: [homelab-ui, architecture, frontend]
updated: 2026-12-18
---

# Homelab UI Tasker

> A workflow editor: cards on a canvas, connected, run **on the server**. The page edits the workflow and follows the run; [[Tasker]] (tasker-service) stores, schedules and runs it. The page doesn't know any card kind: the palette, the forms and the ports come from the service's catalog. The canvas library hides behind an interface, the API behind repository ports.

Previous: [[Homelab UI state and streaming]] · Next: [[Homelab UI delivery]]

## The pieces
| Layer | Holds |
|---|---|
| `domain/` | `workflow.ts` (cards, connections, containers, `cardSubtitle`), `card-catalog.ts` (specs, fields, ports), `field-value.ts`, `run.ts` (statuses, steps by card path), `wrapping.ts`, `owner.ts`, `pane-layout.ts`, the `CanvasEngine` interface, the repositories' interfaces |
| `application/` | `CardCatalogStore`, `WorkflowDocumentStore`, `WorkspaceStore` (tabs and split panes), `CardFavoritesStore`, `RunLauncher`, `RunList`, `WorkflowActions`, `WorkflowsStore`, `EventsStore`, `TaskerAdminStore`, `TaskerControls`, the injection tokens |
| `infrastructure/` | `api/` (one repository per port over `TaskerApi`, plus row mappers), `canvas-engine/` (Rete.js), `storage/` (unsaved canvases per account) |
| `pages/` | `tasker-page` (the editor), `workflows-page`, `events-page`, `admin-page`, linked by `tasker-nav` |

## Cards from the catalog
```text
GET /v1/cards ─► CardCatalogStore ─┬─► card-palette     one entry per creatable kind, by category
                                   ├─► card-inspector   app-card-field per field: text, number, choice,
                                   │                    boolean, pairs, template, code, cron, timezone;
                                   │                    shown_when hides what doesn't apply
                                   └─► Rete engine      input and output ports per kind (labels when several)
```
A new card kind in tasker-service appears in the palette with its form and ports, without a change here ([[Tasker access and cards]]).

## Running a workflow
```text
Run ─► saved and clean?  RunLauncher.runSaved(id) ─► POST /v1/workflows/{id}/runs
       otherwise         RunLauncher.runDraft(draft) ─► POST /v1/runs
         │                                                   │
         ▼                                                   ▼
       follow(runId): GET /v1/runs/{id} every 1.5 s ◄─── tasker-service: runs + run_steps
         │  each step by card path ─► the canvas lights each card
         ▼
       settled (SUCCEEDED, FAILED, CANCELLED) ─► stop; after 20 min: "follow it on Events"
```
1. A saved workflow with no unsaved change runs as saved; anything else runs as a draft, the cards as they are on the canvas. Either way the run keeps a snapshot.
2. `RunLauncher.follow` is an async generator: the store reads it with `for await`, so polling, waiting and the time limit live in one place. The wait is injected (`TASKER_WAIT`), so the spec runs without timers.
3. Steps map to the canvas: `SUCCEEDED` → success, `FAILED` → error, `SKIPPED` → a branch that didn't run, `CANCELLED`.
4. **Cancel** calls `POST /v1/runs/{id}/cancel`; the worker holding the run stops within a second.

The page knows nothing about workers or Kafka: it starts a run and reads it. That's [[Hexagonal architecture]] on the frontend: the stores talk to ports (`WORKFLOW_REPOSITORY`, `RUN_REPOSITORY`, `CARD_CATALOG_REPOSITORY`…), and `tasker.feature.ts` provides the adapters.

## Workflows, Events, Admin
- **Workflows** — your workflows by state (active, paused, archived) with version, next and last run: edit, run now, pause, resume, archive, delete. A row opens its runs below; a run opens its step-by-step detail. It refreshes every 5 s while a run is going.
- **Events** — your runs and your notifications, filtered by status; a failed notification can be retried.
- **Admin** (admins only: route guard `requireAdmin`, and tasker-service answers `/v1/admin` only to `homelab-admins`) — one owner at a time: the same workflow table without Edit and Run now, and their runs. Admins pause, resume, archive, delete and cancel; never run or edit someone else's workflow. `WorkflowActions` serves both pages.

## The canvas behind a port
```ts
export interface CanvasEngine {
  mount(host: HTMLElement, callbacks: CanvasEngineCallbacks): void | Promise<void>;
  sync(state: CanvasEngineState): void;
  fitView(): void | Promise<void>;
  destroy(): void;
}
```
The page owns the state (cards, connections, selection, results) and calls `sync`; the engine reports moves, connections and selection through callbacks. Today's adapter uses Rete.js; swapping it touches one folder.

## Saving
Workflows and favourite cards go to `/api/tasker/v1/…` → tasker-service → schema `tasker`, which shows each account only its own ([[Tasker access and cards]]). Saving an unfinished workflow works: the inspector's workflow panel lists its `problems`. Unsaved canvases are kept in `localStorage` per account (`homelab-ui.tasker.canvases.<account>`).

## Edge cases
- **Code cards are Python**, run in the service's sandbox (`result = input`). A workflow saved when code ran in the browser keeps its JavaScript: rewrite it.
- **HTTP cards run in tasker-service:** they reach what its pod reaches, not what your browser reaches; calls to `.svc` addresses carry tasker-service's own token ([[Tasker access and cards]]).
- **Leaving the page doesn't stop a run.** It goes on in tasker-service; find it on Workflows or Events.
- **Groups and loops:** select cards and *Wrap into* a group or a for-each; their steps show indented under the container in the run detail.

## Check yourself
1. Why does the page poll `GET /v1/runs/{id}` instead of listening for events?
> [!success]- Answer
> The run's state is one row and its steps in PostgreSQL; the page only reaches tasker-service through the portal's `/api/tasker` path. Reading that row every 1.5 s is cheap for one run on one page, and needs no push channel.
2. What does the `CanvasEngine` interface buy you, concretely?
> [!success]- Answer
> The page and the domain never import Rete.js: the page owns the state and calls `sync`, the engine only draws and reports. So swapping the canvas library touches one folder (`infrastructure/canvas-engine/`), and the page's logic is testable without a real canvas.
3. tasker-service adds a card kind. What do you change in homelab-ui?
> [!success]- Answer
> Nothing: the palette, the inspector's fields and the ports are built from `GET /v1/cards`. Only a new *field type* would need a case in `app-card-field`; an unknown one falls back to text.

## Go further
- [Rete.js](https://retejs.org/docs).
- [MDN: async iterators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of).
