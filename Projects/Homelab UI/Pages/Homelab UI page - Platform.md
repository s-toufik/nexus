---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-24
---

# Homelab UI page - Platform

> **Route** `/platform`, for everyone signed in · **reads** `/platform.json` (written at start from `PORTAL_LINKS`) · **code** `projects/portal/src/app/features/platform/`
> Every homelab UI as a card, in groups: the apps (Chat, Tasker, Kitchen), then Delivery, Cluster, Observability, Secrets, Data, AI and Identity. Each card opens the UI and its GitHub issues.

## What is what
```text
 ┌ Platform ─────────────────────────────────────────────────────────────┐
 │ [ Filter the UIs…              ]   (All) (Apps) (Delivery) (Cluster)… │ ①②
 │                                                                       │
 │ Apps                                                                  │ ③
 │ ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐        │
 │ │ Chat             │ │ Tasker           │ │ Kitchen          │        │ ④
 │ │ chat.<tailnet>   │ │ homelab…/tasker/ │ │ homelab…/kitchen/│        │
 │ │ Talk with the…   │ │ Workflows as…    │ │ Recipes with…    │        │
 │ │ [Open]  Issues   │ │ [Open]  Issues   │ │ [Open]  Issues   │        │ ⑤⑥
 │ └──────────────────┘ └──────────────────┘ └──────────────────┘        │
 │ Delivery                                                              │
 │ ┌──────────────────┐                                                  │
 │ │ Argo CD   Admins │                                                  │ ⑦
 └───────────────────────────────────────────────────────────────────────┘
```

| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | Filter the UIs | Keeps the cards whose name, description, group or address hold every word typed. |
| 2 | Group buttons | Show one group, or all. |
| 3 | Group title | The `group` of each link; **Apps** comes first, the others in the order of the list. |
| 4 | Card | The UI's name, its address without `https://`, and what you do there. |
| 5 | Open | The UI: in this tab for an app on the portal's own address (Tasker, Kitchen), in a new tab otherwise. |
| 6 | Issues | The GitHub issues of the repository behind the UI: report a problem or an idea there. |
| 7 | Admins | The card is shown to `homelab-admins` only; the UI refuses everyone else anyway ([[Homelab gateway and sign-in#The platform UIs]]). |

## Use it to
Reach any homelab UI without typing its address, and report a problem with it where it is fixed: its repository's issues.

## How it works
homelab-infra sets `PORTAL_LINKS` in the apps registry (`apps.homelab-ui.values.env`): a JSON list where each link has a `label`, an `https` `url` (built with `{{ .site.tailnet }}`), a `group`, a `description` and optionally `adminOnly` and `issues`. The `issues` address is `{{ include "homelab.github" . }}/<repo>/issues`, derived from homelab-infra's own repository address, so no account name is written in the values. The platform UIs that homelab-infra installs point at homelab-infra's issues; each app at its own repository's.

At start, the image's `40-portal-files.sh` writes the list to `/tmp/portal/platform.json`, and nginx serves the file as it is. `PlatformLinkRepository` reads it once and refuses a link without a label, an `https` url or a group; `visibleGroups` keeps what the person may see, `matching` filters. The links of the **Apps** group are also the apps of the sidebar, Today and Center (`APP_SOURCES`).

## Try it
1. 👀 Open `/platform` as a member of `homelab-users` → the Apps, Grafana and Your account.
2. ✋ Type `logs` in the filter → the cards whose text mentions logs.
3. ✋ In homelab-infra, add a link to `PORTAL_LINKS`, release, then reload → it appears in its group, with no homelab-ui release ([[Homelab - Add an app#Put it on the portal]]).

Back to [[Homelab UI pages]].
