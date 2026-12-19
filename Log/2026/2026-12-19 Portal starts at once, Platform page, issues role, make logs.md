---
type: log
date: 2026-12-19
projects: ["[[Homelab]]", "[[Homelab UI]]"]
tags: [log, homelab, homelab-ui, keycloak]
---

# 2026-12-19 Portal starts at once, Platform page, issues role, make logs

## What we did
- **The portal stayed blank for about 10 s in every new tab.** With no sign-in in the tab, `oidc-client-ts` tried a silent sign-in in a hidden iframe, which the portal's Content-Security-Policy blocks; it waited for its timeout, then redirected. homelab-ui 3.1.0 redirects at once and renews with the refresh token ([[Homelab UI decisions]]).
- **The page with the other UIs came back as Platform.** homelab-infra lists the platform UIs in `PORTAL_LINKS`, nginx serves them as `/platform.json`, and [[Homelab UI page - Platform]] groups them; admins-only links for admins.
- **Issues answered "You don't have access to this", even to an admin.** portal-service checks `app:issues`, which no app declared, so the realm never had it. Apps can now list `extraRoles`; portal-service lists `app:issues`, and every account gets it ([[Homelab decisions]]).
- **`make logs APP=<name>`** follows a Deployment, StatefulSet, DaemonSet or pod by its name, in any namespace ([[Homelab - Check the homelab#3. What a service logged]]).
- Drawing: [[Homelab - Portal start, launcher, issues and logs.excalidraw]].
- Checked: homelab-ui's format, lint, types, 387 tests and build; homelab-infra's `make check`, the rendered realm (`app:issues` in both groups) and links; `make logs` on a Deployment, a pod and a missing name.

## What I learned
- [[OAuth 2.0 and OpenID Connect]]: a silent sign-in needs the page to frame the identity provider; with a strict `default-src 'self'`, a redirect and refresh tokens do the same job without a frame.

## Next
- [x] Merge homelab-ui `fix/sign-in-and-platform` into develop.
- [x] Release homelab-ui 3.1.0; `make deploy APP=homelab-ui VERSION=3.1.0` (homelab-infra v2.2.1).
- [x] Merge homelab-infra `feature/portal-roles-links-logs` into develop.
- [x] Release homelab-infra 2.2.0.
- [x] `/platform.json` serves the five links; a new tab goes to Keycloak in about 70 ms instead of 9 to 12 s.
- [x] Sign out of the portal and in again; check Issues and the Platform page (checked by you).
- [ ] Rewrite homelab-ui's README and `docs/development.md` for 3.x: they still describe the old gateway, Map and People.
