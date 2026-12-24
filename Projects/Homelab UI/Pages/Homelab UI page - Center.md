---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-24
---

# Homelab UI page - Center

> **Route** `/` · **for** everyone (what each person can reach follows their roles) · **talks to** nothing of its own — it only lists the pages the account can open · **code** `projects/portal/src/app/features/center/`, `projects/common/shell/domain/center-style.ts`
> The first page: every page and app as a star in a turning sky, grouped into constellations. Drag to turn, scroll or pinch to zoom, click a star to open it.

> [!note] The screenshot predates 4.0: its constellations are the ones of the time.

![[Homelab UI - Center.webp]]

## What is what
| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | Title & hint | "Center", and the gesture hint for the current style — dragging, zooming, picking a star (Sky) or a scope then a page (the 3D styles). |
| 2 | Legend | One line per constellation (Apps, Operate, Home), its hue and how many stars it holds. |
| 3 | A star | One page or app, placed in its constellation; hover highlights it, a single click flies the view to it and selects it, a double-click (or a second click once selected) opens it. |
| 4 | Zoom controls | `+` / `−` in the corner, besides scroll and pinch; the keyboard's `0` resets the view, arrows turn it. |

## The constellations
Built live from what the account can see (`CenterPage.constellations`): one constellation per section of the sidebar — **Apps** (the apps open to you: Chat, Tasker, Kitchen; an app on another address opens in a new tab) and **Operate** (Platform, Map) — then **Home** (Today and Appearance). A constellation with no star for this account is left out.

## Five styles, one source of truth
Every star comes from the same list regardless of style — only the rendering changes, picked on [[Homelab UI page - Appearance|Appearance]] and read from `CenterStyleStore` (`center-style.ts`, `CENTER_STYLE_IDS`):
- **Sky** (default) — the 2D canvas pictured above: a turning starfield, one star per page, constellation lines, a galaxy backdrop.
- **Ferrofluid**, **Atlas**, **Starmap**, **Contour** — WebGL 3D scenes (`scenes/*.scene.ts`), lazy-loaded through `CENTER_SCENES` only once a non-Sky style is chosen; each turns a constellation into a "scope" (a liquid spike field, a tower, a planet, a mountain) and a star into one of its parts. A scene that fails to mount (no WebGL) falls back to Sky silently (`sceneFailed`, `center-page.ts:636`).

## Use it to
Get anywhere in the app without the sidebar — drag until a constellation reads clearly, click its name to fly to it, then click a star to open that page. On the 3D styles, picking a scope (clicking its name, or waiting for the idle tour to bring it forward) surfaces its pages as labelled parts to pick from.

## How it works
Nothing here calls an app: the page only reads `NavigationStore` (the sidebar's sections, with the apps of `AppsStore`) and the portal's pinned pages. All the astronomy — projecting a sphere to the canvas, the star field, the Milky Way clouds — is pure math in `sky.ts`, redrawn every animation frame.

Left untouched for 6 seconds (`lastInteraction`), the view starts a slow idle spin; after 4 seconds of quiet on a 3D style, `idle-tour.ts`'s `tourScope` begins touring the scopes one by one (`TOUR_TIMING`: 9 s before the first, each shown 7 s, 2.6 s resting between) so the page is never static on a kiosk screen. Any drag, click or key press resets the idle clock (`touch()`).

## Try it
1. 👀 Leave the page alone for a few seconds → the sky starts turning on its own; on a 3D style, it tours each scope in turn.
2. ✋ Click a constellation's name → the view flies to it; click one of its stars → it opens that page.
3. ✋ Open [[Homelab UI page - Appearance|Appearance]] and pick a different Center style → come back here and the same pages now sit on a tower, a planet or a mountain instead of a star.

Back to [[Homelab UI pages]].
