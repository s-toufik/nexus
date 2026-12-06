---
type: log
date: 2026-12-06
projects: ["[[Kitchen Atelier]]", "[[Homelab UI]]", "[[Homelab]]"]
tags: [log, kitchen, gateway]
---

# 2026-12-06 Store products reach the page

## What we did
- **The full Open Food Facts import completed** on kitchen-atelier 0.4.0: 848,959 products in 13 minutes, a progress line every 100,000. The failed run before it had crashed at exit on every attempt (`BackoffLimitExceeded`), the pycraftcore bug fixed in 7.1.1.
- **The gateway let store products through.** Caddy's `/api/kitchen/*` route lists the paths it allows, and `/v1/products` wasn't on the list: every search from the browser got a 404. It is now allowed ([[Homelab gateway and sign-in]]).
- **homelab-ui 2.9.1** says when store products are unavailable, even when nothing else matched. Before, a failing store search showed only `No ingredients match "…"`.

## What I learned
- Diagnose from the inside out: the API answered in 0.04 s from its own pod and the search took 3 ms (`EXPLAIN ANALYZE`), so the fault had to be between the browser and the API.
- A route allowlist must grow with the API it guards: a new endpoint works in tests and in the pod, and still returns 404 through the gateway.
- A page that turns every failure into "nothing found" hides its own bugs: say what failed.

## Next
- [ ] `make apply R=caddy` and `make apply R=homelab-ui` on the server, then search a store product from Kitchen → Ingredients.
