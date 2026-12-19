---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-19
---

# Homelab UI page - Issues

> **Route** `/issues`, access `app:issues` · **saves to** portal-service (`/api/portal/v1/issues`) · **code** `src/app/features/issues/`
> Report an issue with a few words, what happened, and an optional screenshot — then, for admins, see every report so far, grouped Open / Fixed / Skipped.

![[Homelab UI - Issues.webp]]

## What is what
| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | Page title | "Report an issue" — anyone with access to this page can file one. |
| 2 | What's wrong | A short title (up to 200 characters). |
| 3 | What happened | A free-text description (up to 4000 characters): what you were doing, what you expected instead. |
| 4 | Screenshot (optional) | Drop a file, paste one (⌘V), or click to choose — resized client-side before upload. |
| 5 | Send report | Submits the form; the page the report was filed from and the browser's user agent are attached automatically. |
| 6 | Reported issues (admins) | Every report so far, grouped **Open** / **Skipped** / **Fixed**, each with its own status dropdown and a peek at its screenshot. |

Everyone has `app:issues`: `homelab-users` get it from the realm's `userRoles`, `homelab-admins` have every role. portal-service checks it on every issue call, so without it the page opens for an admin but the list answers "You don't have access to this" ([[Homelab gateway and sign-in]]).

## Use it to
Flag something broken without leaving the app or writing an email — the page you were on and your browser are captured for you, so the report already has the context a fix needs.

## How it works
A report is a small, fixed shape (`report.ts`): title, description, the page's own path, the `navigator.userAgent` string, and an optional screenshot — stored as a status (`open` / `fixed` / `wont_fix`) an admin can change from the list. A pasted or dropped image is resized client-side (`image-resize.ts`) before it's sent, so a full-resolution screen capture doesn't bloat the request. The admin-only list (`IssueListStore`) only loads for an account with the admin role; everyone else only ever sees the form.

## Try it
1. ✋ Paste a screenshot into the form (⌘V after a capture) → it appears as a thumbnail before you send.
2. 👀 As an admin, change a report's status to **Fixed** → it moves from the Open group to the Fixed one immediately.

Back to [[Homelab UI pages]].
