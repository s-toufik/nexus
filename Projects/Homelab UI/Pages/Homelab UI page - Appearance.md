---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-18
---

# Homelab UI page - Appearance

> **Route** `/appearance` · **for** everyone, saved per account · **code** `src/app/shell/appearance/`, `src/app/shell/domain/theme-preferences.ts`, `agent-cast.ts`, `center-style.ts`
> Theme, [[Homelab UI page - Center|Center]] style and agent cast — three independent choices, each saved on the account, previewed live before you pick.

![[Homelab UI - Appearance.webp]]
![[Homelab UI - Appearance styles.webp]]

## What is what
| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | Live preview | A miniature [[Homelab UI page - Today|Today]] card, rendered in whatever theme is currently previewed or chosen — the greeting, a waiting plan, the Review button. |
| 2 | Match my device | Follows the OS's light/dark setting instead of a fixed theme: `Light` by day, `Navy` at night — "Now:" shows which one is active this moment. |
| 3 | A theme | Everyday (Navy, Light, Contrast, Blossom, Lilac, Forest) or Storybook (Wizarding, Dragon Rider, Demigod, Regency) — click to apply; the check marks the active one. |
| 4 | Center style | The five looks [[Homelab UI page - Center|Center]] can take — Sky, Ferrofluid, Atlas, Starmap, Contour — picked the same way, with its own one-line description. |
| 5 | Agent cast | Which set of characters the Assistant and agent scenes use (Homelab, Wizarding, Dragon Rider, a dozen others, or your own sprites) — defaults to following the theme (a Storybook theme picks its matching cast automatically) but can be set on its own. |

## Use it to
Pick a theme by how it actually looks on a real card, not a swatch — then, separately, decide whether the agents around the app should match that theme's cast or keep their own.

## How it works
Theme, Center style and cast each live in their own tiny store (`ThemeStore`, `CenterStyleStore`, `CastStore`), each reading and writing its own field of `PreferencesStore` — so switching theme never resets the Center style or cast, and vice versa. `PreferencesStore` saves them on your account with portal-service (`PATCH /api/portal/v1/me/preferences`), and keeps a copy in `localStorage` so the next visit paints in your theme before the call answers. A Storybook theme suggests its matching cast (`THEME_CASTS` in `agent-cast.ts`: Wizarding→Wizarding, Dragon→Dragon Rider, Demigod→Demigod, Regency→Regency) only while the cast choice itself is left at `'theme'` (the default) — pick a cast explicitly and it stops following the theme. Every page's own colour tokens are aliases onto the active theme's palette (`--surface`, `--text`, `--hue-*`), which is how a single page like [[Homelab UI page - Kitchen|Kitchen]] follows whichever theme is picked here without its own switch.

## Try it
1. ✋ Turn on **Match my device**, then switch your OS to dark mode → the app follows without a reload.
2. ✋ Pick **Wizarding** → the live preview above changes, and the agent cast quietly switches to Wizarding too (unless you'd picked a cast of your own already).
3. 👀 Open [[Homelab UI page - Center|Center]] after picking a different Center style → the same pages now sit in that style's scene instead of the sky.

Back to [[Homelab UI pages]].
