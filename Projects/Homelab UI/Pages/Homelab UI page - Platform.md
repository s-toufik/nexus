---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-20
---

# Homelab UI page - Platform

> **Route** `/platform`, for everyone signed in · **reads** `/platform.json` (nginx, from `PORTAL_LINKS`) · **code** `src/app/features/platform/`
> The platform UIs, each at its own address, grouped and opened in a new tab: Argo CD, Headlamp, Grafana, Prometheus, Alertmanager, both Alloy pipelines, OpenBao, Kafka UI, llama-swap, your Keycloak account and the Keycloak admin console.

## What is what
| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | Group title | Delivery, Cluster, Observability, Secrets, Data, AI, Identity: the `group` of each link, in the order of the list. |
| 2 | Card | The UI's name, its address without `https://`, and what you do there. |
| 3 | Open | Opens the address in a new tab; each UI signs you in with Keycloak itself. |

Links marked `adminOnly` (every one but Grafana and Your account) are shown to `homelab-admins` only; the UIs refuse everyone else anyway, by themselves or through the oauth2-proxy in front of them ([[Homelab gateway and sign-in#The platform UIs]]).

## Use it to
Reach an operator tool without typing its address: the list is the same for everyone, and it changes with homelab-infra, not with a homelab-ui release.

## How it works
homelab-infra sets `PORTAL_LINKS` in `apps.homelab-ui.values.env`: a JSON list where each link has a `label`, an `https` `url` (built with `{{ .site.tailnet }}`), a `group`, a `description` and optionally `adminOnly`. nginx serves it as `/platform.json`. The page reads it once (`PlatformLinkRepository`), refuses a link without a label, an `https` url or a group, and groups what the person may see (`visibleGroups`). See [[Homelab gateway and sign-in]].

## Try it
1. 👀 Open `/platform` as a member of `homelab-users` → Grafana and Your account only.
2. ✋ In homelab-infra, add a link to `PORTAL_LINKS`, release, then reload the page → it appears in its group, with no homelab-ui release.

Back to [[Homelab UI pages]].
