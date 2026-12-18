---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-18
---

# Homelab UI page - Assistant

> **Route** `/assistant`, `/assistant/<conversation id>`, and a drawer beside any page · **for** everyone; each agent answers only with its role `agent:<name>` · **talks to** the chosen agent, `/api/agents/<name>/v1/…` · **code** `src/app/features/agent/pages/assistant-page/`, `src/app/shell/assistant-drawer/`
> Talk to one of the homelab's agents — the supervisor by default, which answers itself or hands the work to the others: it answers, or proposes a plan that uses tools, runs it when you say yes, and streams its words as it writes them. The drawer is the same conversation beside the page you're on.

![[Homelab UI - Assistant.webp]]

## What is what
| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | Assistant | The drawer. Drag its left edge to resize (double-click resets); Esc or ✕ closes it. |
| 2 | Model | The model the agent uses for this conversation, from its `/v1/models`. |
| 3 | New conversation | Start over. |
| 4 | Open in the Assistant page | Continue full screen, with the conversation list beside it. |
| 5 | Your question | |
| 6 | Answer | Streamed, with its usage below. |
| 7 | Composer | |
| 8 | The page | Still usable beside it; on a wide screen it makes room. |

## Use it to
Ask about what you're looking at — *"why did the kitchen refresh fail last night?"* — without leaving the page; on the full page, pick up any conversation of the last 7 days.

## How it works — and its limit
Both send `POST /v1/api2a` with `{message, model_name, request_id, auto_approve}` and the access token, and read the answer as server-sent events ([[Agent runtime - Call the API]]). The conversation is kept by the agent, under your account, so it follows you to another device. **The page's content isn't sent.** The agent doesn't see your screen: paste the line or name the service and time, and it can look it up with its tools.

## What the homelab showed (2026-11-11)
Asked what a page showed, it answered from general knowledge — plausible, partly wrong, because it never saw the page.

> [!question]- Check: how do you get a useful answer about a log line from the assistant?
> Give it the facts it can't see: paste the line, or name the service and the time, and ask the observation agent to look in Loki (`grafana_*` tools).

Back to [[Homelab UI pages]].
