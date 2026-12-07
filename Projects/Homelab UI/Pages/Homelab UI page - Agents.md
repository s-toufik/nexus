---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-06
---

# Homelab UI page - Agents

> **Route** `/agents` · **for** everyone (each person sees only the agents their account can use) · **reads** Prometheus (`http_server_active_requests`, `agent_delegations_active`) and the current conversation's own stream · **code** `src/app/features/agent/pages/agents-page/`
> A live map of the Assistant and its helper agents as animated scenes, with lines drawn when the Assistant asks one of them to work.

![[Homelab UI - Agents.webp]]

## What is what
| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | A helper's scene | One agent (Kitchen, Security, Travel, Observation, Coding, Analysis…), drawn as an animated pixel scene whose mood (resting / working / waiting for you / needs a look) changes its pose. Click to select it. |
| 2 | Assistant (the hub) | The supervisor, in the centre; selected by default. The connecting lines run from here to each helper it's currently delegating to. |
| 3 | Selected agent's line | "`<mood>`, ready to hand off the work." / what it's doing — a one-line status for whichever card is selected, with an **Ask Assistant** shortcut into its conversation. |
| 4 | Live caption | Explains the 5-second poll: an agent works while it answers anyone, and a line shows while the Assistant waits on a task it handed to that agent. |

## Use it to
See who's actually doing something right now without opening every conversation — a helper glowing "working" has live requests in flight; a line from the Assistant means it delegated to that helper and is waiting on the result.

## How it works
Every 5 seconds (`POLL_MS`), two PromQL vectors are pulled: `sum by (job, service_name) (http_server_active_requests{job=~"(.+/)?agent-.+"})` for who's actively serving a request, and `sum by (...) (agent_delegations_active)` for who's mid-delegation and to whom — the exact metrics [[Agent runtime]] exposes per agent pod. That poll only runs if the account can see Metrics or Dashboards; otherwise the map falls back to what the open conversation's own event stream already shows (`delegationsInProgress`), so a non-admin still sees their own agent light up without needing Prometheus access.

A helper's mood (`moodOf`) folds together the server's active-request count, any delegation aimed at it, and whether its own conversation is mid-stream, into one of `working` / `waiting` / `trouble` / `idle`. The layout (`mapLayout`) lays helpers in a circle around the hub on wide screens, in two columns on narrow ones, and the curved connector (`linkPath` / `gutterPath`) bends around the hub rather than crossing straight through it.

## Try it
1. 👀 Ask the Assistant something that needs a tool another agent owns → within 5 seconds a line lights up from the Assistant to that helper, and its card reads "asked by Assistant."
2. ✋ Click a resting helper's card → its own line and **Ask Assistant** shortcut appear, even with nothing happening.

Back to [[Homelab UI pages]].
