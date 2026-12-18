---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-18
---

# Homelab UI page - Agents

> **Route** `/agents` · **for** everyone (each person sees only the agents their account can use) · **reads** each agent's activity (`/api/agents/<name>/v1/activity`) and the current conversation's own stream · **code** `src/app/features/agent/pages/agents-page/`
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
Every 5 seconds (`ACTIVITY_POLL_MS`), `AgentActivityStore` asks each agent the account may use for its activity, `GET /v1/activity`: the turns it is running and the tasks it has handed to other agents ([[Agent runtime]]). The open conversation's own event stream fills in between two polls, so your own agent lights up at once.

A helper's mood (`moodOf`) folds together its running turns, any delegation aimed at it, and whether its own conversation is mid-stream, into one of `working` / `waiting` / `trouble` / `idle`. The layout (`mapLayout`) lays helpers in a circle around the hub on wide screens, in two columns on narrow ones, and the curved connector (`linkPath` / `gutterPath`) bends around the hub rather than crossing straight through it.

## Try it
1. 👀 Ask the Assistant something that needs a tool another agent owns → within 5 seconds a line lights up from the Assistant to that helper, and its card reads "asked by Assistant."
2. ✋ Click a resting helper's card → its own line and **Ask Assistant** shortcut appear, even with nothing happening.

Back to [[Homelab UI pages]].
