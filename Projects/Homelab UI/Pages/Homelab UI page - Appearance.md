---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-24
---

# Homelab UI page - Appearance

> **Route** `/appearance` in every app · **for** everyone, saved per account · **code** `projects/common/shell/appearance/`, `projects/common/shell/domain/theme-preferences.ts`, `center-style.ts`
> Theme and [[Homelab UI page - Center|Center]] style — two independent choices, each saved on the account and the same in the portal, Tasker and Kitchen, previewed live before you pick.

> [!note] The screenshots predate 4.0: they still show the agent cast, removed with the assistant.

![[Homelab UI - Appearance.webp]]
![[Homelab UI - Appearance styles.webp]]

## What is what
| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | Live preview | A miniature card, rendered in whatever theme is currently previewed or chosen. |
| 2 | Match my device | Follows the OS's light/dark setting instead of a fixed theme: `Light` by day, `Navy` at night — "Now:" shows which one is active this moment. |
| 3 | A theme | Everyday (Navy, Light, Contrast, Blossom, Lilac, Forest) or Storybook (Wizarding, Dragon Rider, Demigod, Regency) — click to apply; the check marks the active one. |
| 4 | Center style | The five looks [[Homelab UI page - Center|Center]] can take — Sky, Ferrofluid, Atlas, Starmap, Contour — picked the same way, with its own one-line description. |

## Use it to
Pick a theme by how it actually looks on a real card, not a swatch, once for every app.

## How it works
Theme and Center style each live in their own store (`ThemeStore`, `CenterStyleStore`), each reading and writing its own field of `PreferencesStore` — so switching theme never resets the Center style. `PreferencesStore` saves them on your account with portal-service (`PATCH /api/portal/v1/me/preferences`) and keeps a copy in `localStorage`, so the next visit paints in your theme before the call answers. Each app loads the preferences before its first page (`provideShell`), so Tasker and Kitchen open in the theme picked on the portal. Every page's colour tokens are aliases onto the active theme's palette (`--surface`, `--text`, `--hue-*`), which is how [[Homelab UI page - Kitchen|Kitchen]] follows whichever theme is picked here without its own switch.

## Try it
1. ✋ Turn on **Match my device**, then switch your OS to dark mode → the app follows without a reload.
2. ✋ Pick **Wizarding**, then open `/kitchen/` → Kitchen is parchment too.
3. 👀 Open [[Homelab UI page - Center|Center]] after picking a different Center style → the same pages now sit in that style's scene instead of the sky.

Back to [[Homelab UI pages]].
