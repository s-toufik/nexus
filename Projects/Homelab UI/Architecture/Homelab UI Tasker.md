---
type: architecture
project: "[[Homelab UI]]"
order: 3
tags: [homelab-ui, architecture, frontend]
updated: 2026-12-08
---

# Homelab UI Tasker

> A workflow editor: blocks on a canvas, connected, run **on the server**. The page edits the graph and follows the run; [[Tasker]] (tasker-api and tasker-executor) stores, schedules and runs it. The canvas library hides behind an interface, the API behind repository ports.

Previous: [[Homelab UI state and streaming]] · Next: [[Homelab UI delivery]]

## The pieces
| Layer | Holds |
|---|---|
| `domain/` | `workflow.ts` (blocks, connections, each kind's config), `block-kind.ts`, `run.ts` (statuses, `blockResults`), `task.ts`, `triggered-task.ts`, `owner.ts`, `grouping.ts`, `pane-layout.ts`, the `CanvasEngine` interface, the repositories' interfaces |
| `application/` | `WorkflowDocumentStore`, `WorkspaceStore` (tabs and split panes), `BlockFavoritesStore`, `RunLauncher`, `TasksStore`, `EventsStore`, `TaskerAdminStore`, `TaskerControls`, the injection tokens |
| `infrastructure/` | `api/` (one repository per port over `TaskerApi`, plus row mappers), `canvas-engine/` (Rete.js), `storage/` (unsaved canvases per account) |
| `pages/` | `tasker-page` (the editor), `tasks-page`, `events-page`, `admin-page`, linked by `tasker-nav` |

## Running a graph
```text
Run ─► RunLauncher.start(draft) ─► POST /v1/tasks ─────► tasker-api ─► Kafka ─► tasker-executor
         │                          { task, run }                                   │
         ▼                                                                          ▼
       follow(runId): GET /v1/runs/{id} every 1.5 s ◄────── task_runs ◄──── progress events
         │  each RunDetail ─► blockResults() ─► the canvas lights each block
         ▼
       settled (SUCCEEDED, FAILED, CANCELLED, …) ─► stop; after 20 min: "follow it on Events"
```
1. `WorkflowDocumentStore.toTaskDraft()` sends the graph as it is on the canvas, saved or not: a run is a snapshot.
2. `RunLauncher.follow` is an async generator: the store reads it with `for await`, so polling, waiting and the time limit live in one place. The wait is injected (`TASKER_WAIT`), so the spec runs without timers.
3. `blockResults` maps each block's outcome to the canvas: `SUCCEEDED` → success, `FAILED` → error, `SKIPPED` → skipped (a branch that didn't run).
4. **Cancel** calls `POST /v1/runs/{id}/cancel`; the executor stops between blocks.

The page knows nothing about Kafka or the executor: it starts a task and reads its run. That's [[Hexagonal architecture]] on the frontend: the stores talk to ports (`TASK_REPOSITORY`, `RUN_REPOSITORY`…), and `tasker.feature.ts` provides the adapters.

## Tasks, Events, Admin
- **Tasks** — your one-off tasks (kept 24 h) and your scheduled ones (cron, timezone): run now, pause, resume, change the graph or the schedule, invalidate, delete.
- **Events** — your runs and your notifications, filtered by status; a run opens its block-by-block detail; a failed notification can be retried. It refreshes every 5 s while something is still going.
- **Admin** (admins only: route guard `requireAdmin`, Caddy's `admin_only` on `/v1/admin`) — every owner's tasks and runs. Admins can pause, resume, invalidate, delete and cancel; never run or edit someone else's graph.

## The canvas behind a port
```ts
export interface CanvasEngine {
  mount(host: HTMLElement, callbacks: CanvasEngineCallbacks): void | Promise<void>;
  sync(state: CanvasEngineState): void;
  fitView(): void | Promise<void>;
  destroy(): void;
}
```
The page owns the state (blocks, connections, selection, results) and calls `sync`; the engine reports moves, connections and selection through callbacks. Today's adapter uses Rete.js; swapping it touches one folder.

## Saving
Workflows and favourite blocks go to `/api/tasker/v1/…` → tasker-api → schema `tasker`, which shows each account only its own rows ([[Tasker access and cards]]). Unsaved canvases are kept in `localStorage` per account (`homelab-ui.tasker.workspace.<account>`).

## Edge cases
- **Code blocks are Python**, run in the executor's sandbox (`result = input`). A workflow saved when code ran in the browser keeps its JavaScript: rewrite it.
- **HTTP blocks run on the server:** they reach what tasker-executor's NetworkPolicy allows, not what your browser reaches.
- **Leaving the page doesn't stop a run.** It goes on in the executor; find it on Events.
- **Groups:** a grouped block is a sub-graph; the executor flattens it before running.

## Check yourself
1. Why does the page poll `GET /v1/runs/{id}` instead of listening to Kafka?
> [!success]- Answer
> A browser can't (and shouldn't) talk to Kafka: the broker is inside the cluster, and the page only reaches the gateway's `/api/…` routes. tasker-api already folds the progress events into `task_runs`; the page reads that row. Polling every 1.5 s is cheap for one run on one page.
2. What does the `CanvasEngine` interface buy you, concretely?
> [!success]- Answer
> The page and the domain never import Rete.js: the page owns the state and calls `sync`, the engine only draws and reports. So swapping the canvas library touches one folder (`infrastructure/canvas-engine/`), and the page's logic is testable without a real canvas.
3. A run is still going when you close the tab. What happens to it?
> [!success]- Answer
> Nothing: it runs in tasker-executor, not in the tab. Only the following stops. The run, its blocks and any notification it sent are on the Events page.

## Go further
- [Rete.js](https://retejs.org/docs).
- [MDN: async iterators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for-await...of).
