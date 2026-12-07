---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-06
---

# Homelab UI page - Today

> **Route** `/today` · **for** everyone (the homelab numbers only for admins) · **reads** the account's own conversations, and, for admins, [[Homelab UI page - Status|Status]]'s live gauges and alerts · **code** `src/app/features/today/`
> A short briefing: the date, a greeting, one or two sentences of what matters, then only what has something — waiting plans, the homelab in three numbers, recent conversations.

![[Homelab UI - Today.webp]]

## What is what
| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | Date | Day of week and date, written out (`dateLine`), in capitals. |
| 2 | Greeting | "Good night/morning/afternoon/evening, `<first name>`." — the part of day from the clock, the name from the account's username, first segment before `.`/`_`/`-`, capitalised (`displayName`). |
| 3 | Briefing sentences | Plain-language summary: a waiting plan, the homelab's health, one warning to look at — or "Nothing is waiting for you" when there's truly nothing (`briefing()`, `today/domain/briefing.ts`). |
| 4 | Homelab gauges (admins) | CPU / Memory / Disk, the same numbers as [[Homelab UI page - Status|Status]]'s node card. |

## Use it to
Land somewhere useful instead of the Center globe every time — see at a glance whether anything needs you (a plan to approve, an alert firing) before deciding where to go next.

## How it works
`briefing()` is pure text logic over a small fact sheet (waiting plans, and for admins only, the homelab's online/total apps, alert count and first warning) — no formatting decision lives in the template, so the same function is unit-tested on its own (`briefing.spec.ts`). The date and greeting are computed once from `new Date()` at page load, not a ticking clock. For admins the page starts `ControlCenterStore` (shared with the Map page's node gauges) and refreshes `FeatureStatusStore`'s summary; neither runs for a non-admin account, since the sentence that would use them is left out of `briefing()`'s input entirely.

Below the briefing, waiting conversations (plans ready to approve) and up to four recent ones are listed from `AgentStore`, filtered to agents the account is allowed to use — the same list the [[Homelab UI page - Agent|Assistant]] page reads.

## Try it
1. 👀 Come back after midnight → the greeting switches to "Good night."
2. 👀 As an admin, have an alert firing in Prometheus → the briefing's second sentence names it instead of saying the homelab is healthy.

Back to [[Homelab UI pages]].
