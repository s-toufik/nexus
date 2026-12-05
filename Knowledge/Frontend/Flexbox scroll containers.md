---
type: concept
domain: Frontend
level: intermediate
tags: [concept, frontend, css]
updated: 2026-12-05
---

# Flexbox scroll containers

> An element with `overflow-y: auto` scrolls only when its height is smaller than its content, and in a flex column that happens only if every box above it has a bounded height and lets its children shrink (`min-height: 0`).

## Why it matters
- A page that "can't scroll" is usually not a JavaScript bug: some box in the chain grew to fit its content, so the box that should scroll is as tall as what it holds and has nothing to scroll.
- An app shell that fills the window (`height: 100dvh; overflow: hidden`) clips whatever grows past it, silently.

## How it works
- A flex item's default `min-height` is `auto`: it may not shrink below its content. `min-height: 0` lets `flex: 1` give it exactly the space left, and then its own `overflow-y: auto` scrolls.
- The chain must hold at every level: shell (fixed height) → content area (`flex: 1; min-height: 0`) → page host → the scrolling element.
- In Angular, a component's host element is `display: inline` unless its styles set it. Inside a flex container it becomes a flex item with `min-height: auto`, so it grows with its content. A page host needs `:host { display: flex; flex-direction: column; flex: 1 1 auto; min-height: 0; }`.
- On a phone the shell can let the document itself scroll instead (`height: auto`), which hides the bug there: it shows on wide screens only.

## In our projects
- [[Homelab UI]]: `layout.scss` sizes the shell and its `.layout__content`; every page's `.hl-page` scrolls (`overflow-y: auto`), and each page component sets the `:host` rule above. The Ingredients and Recipes pages lacked it, so their tables were clipped on desktop ([[Homelab UI page - Kitchen]], 2026-12-05).

## Pitfalls we met
- Checking on a phone first: the document scrolls there, so the page looked fine.
- Looking for a stuck scroll lock: [[Homelab UI]] locks the body while a modal is open, which also freezes scrolling, but here the body was never locked.

## Check yourself
1. A page's table is cut off at the bottom of the window and the wheel does nothing. The page's own element has `overflow-y: auto`. What do you check first?
> [!success]- Answer
> Its height: if `clientHeight` equals `scrollHeight`, it grew to fit its content. Walk up the boxes to find the one without a bounded height or `min-height: 0`, often the component's host.
2. Why does `flex: 1` alone not make a flex child scroll?
> [!success]- Answer
> Its `min-height` is `auto`, so it never shrinks below its content; `flex: 1` only distributes space that is left. `min-height: 0` lets it shrink, and its overflow then scrolls.

## Go further
- [MDN: min-height and flex items](https://developer.mozilla.org/en-US/docs/Web/CSS/min-height) — the `auto` value for flex items.
- [MDN: overflow](https://developer.mozilla.org/en-US/docs/Web/CSS/overflow) — when an element becomes a scroll container.
