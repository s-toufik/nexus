---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-24
---

# Homelab UI page - Today

> **Route** `/today` · **for** everyone · **reads** nothing of its own: the apps open to you, from `/platform.json` · **code** `projects/portal/src/app/features/today/`
> The date, a greeting, and your apps one click away.

![[Homelab UI - Today.webp]]

> [!note] The screenshot predates 4.0: it still shows the plans and conversations Today listed when the assistant was part of the portal.

## What is what
| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | Date | Day of week and date, written out (`dateLine`), in capitals. |
| 2 | Greeting | "Good night/morning/afternoon/evening, `<first name>`." — the part of day from the clock, the name from the account's username, first segment before `.`/`_`/`-`, capitalised (`displayName`). |
| 3 | Briefing | How many apps are one click away, and that every homelab UI is on Platform (`briefing()`). |
| 4 | Apps | A card per app open to you (Chat, Tasker, Kitchen): the **Apps** group of Platform. |

## Use it to
Start the day in one click: the chat, your workflows, the recipe for tonight.

## How it works
`briefing()`, `greeting()` and `displayName()` are pure functions in `today/domain/briefing.ts`, tested on their own. The date and greeting are computed once at page load; the name comes from the token's username. The cards come from `AppsStore.links`: the links of `APP_SOURCES` that the person may use, the same list as the sidebar's Apps and Center's Apps constellation.

## Try it
1. 👀 Come back after midnight → the greeting switches to "Good night."
2. ✋ Pick **Tasker** → `/tasker/`, already signed in.

Back to [[Homelab UI pages]].
