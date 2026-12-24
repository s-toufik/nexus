---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-24
---

# Homelab UI page - Tasker

> **App** Tasker, at `/tasker/` (Editor), `/tasker/workflows`, `/tasker/events`, `/tasker/admin` · **for** people given Tasker (`app:tasker`) (your own workflows), admins (Admin tab) · **talks to** tasker-service (`/api/tasker/v1/…`) and notification-service (`/api/notifications/v1/…`) · **code** `projects/tasker/src/app/features/tasker/`
> Build workflows by connecting cards on a canvas, run them or schedule them on the server, follow every run and notification.

![[Homelab UI - Tasker.webp]]

> [!note] The screenshot predates server-side runs and the card catalog: it has no Workflows / Events / Admin tabs and still shows blocks and the JavaScript Code block.

## What is what
| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | Workflow name | Rename the workflow on the open canvas. |
| 2 | Save state | *Not saved yet* / *Saved*. Nothing is stored until you press Save. |
| 3 | Cards | The palette, from tasker-service's catalog: **Trigger** (by hand or on a schedule), **HTTP**, **Code** (Python), **Transform**, **Condition** (true / false), **Delay**, **Agent**, **Notification** (Slack or email), **For each**, **Group**, **Output**. |
| 4 | Favorites | Cards you saved with their settings, ready to reuse. |
| 5 | Card | One step; its subtitle shows its first setting, or what it does. |
| 6 | Port | Drag from a card's output port to another's input: the first card's result becomes the second's input. A Condition has two outputs, `true` and `false`. |
| 7 | Split | Open another canvas side by side or stacked. |
| 8 | Arrange | Lay the cards out and fit them to the view. |
| 9 | Save · Run · Cancel | Store the workflow (a new version each time); run it on the server and follow the run (*Queued…*, *Running…*); cancel it. |
| 10 | Workflows | Your saved workflows (only yours), and **New canvas**. |
| 11 | Inspector | The selected card: its name, its settings, its last result. Several selected: wrap them into a group or a for-each. Nothing selected: the workflow's description, schedule and problems. |
| 12 | Editor · Workflows · Events · Admin | The editor; your workflows and their runs; your runs and notifications; one owner's at a time (admins). |

## Use it to
Automate a check you do by hand, on a schedule: *every morning, ask Prometheus for disk usage and send me a notification if it's above 80 %* ([[Tasker - Watch the homelab every day]]); *call an API, reshape the answer, ask the agent to summarise it*. Shift-click several cards and wrap them into a group, or into a for-each to run them once per item of a list.

## How it works
The page edits the workflow and follows the run; [[Tasker]] runs it: tasker-service queues the run, a run worker walks its cards and records each step, and a Notification card becomes a message [[Notification service]] posts on Slack or sends by email. The page polls the run every 1.5 s while it's open ([[Homelab UI Tasker]]).

## Try it
1. ✋ Add Trigger → Code (`result = {"hello": "world"}`) → Output, connect them, **Run** → the Output shows `{"hello": "world"}`.
2. ✋ Add a Notification card after the Code card (channel `slack`), **Run** → Events shows the run and a notification for you, `SENT` once posted.
3. ✋ Set the Trigger to `schedule` (`0 8 * * *`, your timezone), **Save** → Workflows shows it `ACTIVE` with its next run; **Pause** it. (Undo: delete it.)

> [!question]- Check: you close the tab while a run is *Running…*. Is the run lost?
> No. It runs in tasker-service, not in your browser; only the page's following stops. Open Events to see how it ended.

Back to [[Homelab UI pages]].
