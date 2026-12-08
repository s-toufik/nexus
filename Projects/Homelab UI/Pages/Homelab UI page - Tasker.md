---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-08
---

# Homelab UI page - Tasker

> **Route** `/tasker`, `/tasker/tasks`, `/tasker/events`, `/tasker/admin` · **for** people given Tasker (your own workflows), admins (Admin tab) · **talks to** tasker-api (`/api/tasker/v1/…`) and notification-service (`/api/notifications/v1/…`) · **code** `src/app/features/tasker/`
> Build small automations by connecting blocks on a canvas, run them or schedule them on the server, follow every run and notification.

![[Homelab UI - Tasker.webp]]

> [!note] The screenshot predates server-side runs: it has no Tasks / Events / Admin tabs and still shows the JavaScript Code block.

## What is what
| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | Workflow name | Rename the workflow on the open canvas. |
| 2 | Save state | *Not saved yet* / *Saved*. Nothing is stored until you press Save. |
| 3 | Blocks | Click to add: **Trigger** (run or schedule), **HTTP request**, **Code** (Python), **Transform** (reshape data), **Agent** (ask an agent, optionally approving its tool calls), **Notification** (send yourself a message), **Output** (show the final result). |
| 4 | Favorites | Blocks you saved with their settings, ready to reuse. |
| 5 | Block | One step; its subtitle says what's missing (`No URL set`). |
| 6 | Port | Drag from a block's right port to another's left port: the first block's result becomes the second's input. |
| 7 | Split | Open another canvas side by side or stacked. |
| 8 | Arrange | Lay the blocks out and fit them to the view. |
| 9 | Save · Run · Cancel | Store the workflow; send it to the server and follow the run (*Queued…*, *Running…*); cancel it. |
| 10 | Workflows | Your saved workflows (only yours), and **New canvas**. |
| 11 | Inspector | The selected block: its name, its settings, its last result (success, error or skipped). |
| 12 | Editor · Tasks · Events · Admin | The editor; your tasks and schedules; your runs and notifications; every owner's (admins). |

## Use it to
Automate a check you do by hand, on a schedule: *every morning, ask Prometheus for disk usage and send me a notification if it's above 80 %*; *call an API, reshape the answer, ask the agent to summarise it*. Shift-click several blocks to group them into one reusable block.

## How it works
The page edits the graph and follows the run; [[Tasker]] runs it: tasker-api records a task, tasker-executor runs its blocks and reports each one, and a Notification block becomes a message [[Notification service]] delivers. The page polls the run every 1.5 s while it's open ([[Homelab UI Tasker]]).

## Try it
1. ✋ Add Trigger → Code (`result = {"hello": "world"}`) → Output, connect them, **Run** → the Output shows `{"hello": "world"}`.
2. ✋ Add a Notification block after the Code block, **Run** → Events shows the run and a notification for you, `SENT` once delivered.
3. ✋ **Save**, then Tasks → schedule it (`0 8 * * *`) → it appears under Scheduled; **Pause** it. (Undo: delete it.)

> [!question]- Check: you close the tab while a run is *Running…*. Is the run lost?
> No. It runs in tasker-executor, not in your browser; only the page's following stops. Open Events to see how it ended.

Back to [[Homelab UI pages]].
