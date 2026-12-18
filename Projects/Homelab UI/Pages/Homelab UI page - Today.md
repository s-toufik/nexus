---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-18
---

# Homelab UI page - Today

> **Route** `/today` · **for** everyone (the apps' health only for admins) · **reads** the account's own conversations from each agent, and, for admins, each app's readiness · **code** `src/app/features/today/`
> A short briefing: the date, a greeting, one or two sentences of what matters, then only what has something — waiting plans, recent conversations.

![[Homelab UI - Today.webp]]

## What is what
| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | Date | Day of week and date, written out (`dateLine`), in capitals. |
| 2 | Greeting | "Good night/morning/afternoon/evening, `<first name>`." — the part of day from the clock, the name from the account's username, first segment before `.`/`_`/`-`, capitalised (`displayName`). |
| 3 | Briefing sentences | Plain-language summary: a waiting plan, and for admins how many apps answer — or "Nothing is waiting for you" when there's truly nothing (`briefing()`, `today/domain/briefing.ts`). |
| 4 | Waiting and recent | Plans waiting for your yes, then up to four recent conversations. |

## Use it to
Land somewhere useful instead of the Center globe every time — see at a glance whether anything needs you (a plan to approve, an app that doesn't answer) before deciding where to go next.

## How it works
`briefing()` is pure text logic over a small fact sheet (waiting plans, and for admins only, how many of the apps answer) — no formatting decision lives in the template, so the same function is unit-tested on its own (`briefing.spec.ts`). The date and greeting are computed once from `new Date()` at page load, not a ticking clock; the name comes from the token's username. For admins the page refreshes `FeatureStatusStore`, which calls each app's `/actuator/health/readiness`; it doesn't run for a non-admin account, since the sentence that would use it is left out of `briefing()`'s input entirely.

Below the briefing, waiting conversations (plans ready to approve) and up to four recent ones are listed from `AgentStore`, filtered to agents the account is allowed to use — the same list the [[Homelab UI page - Assistant|Assistant]] page reads, loaded from each agent's `/v1/conversations`.

## Try it
1. 👀 Come back after midnight → the greeting switches to "Good night."
2. 👀 As an admin, scale an app to zero → the briefing says how many apps answer, one fewer than the total.

Back to [[Homelab UI pages]].
