---
type: guide
project: "[[Homelab UI]]"
tags: [guide, homelab-ui, access]
updated: 2026-12-18
---

# Homelab UI - Give someone a page

> Add a person, give or take a page, and make a new page grantable. A page is opened by a realm role; people get roles through their Keycloak group.

**Where:** your Mac, and Keycloak's admin console at `https://keycloak.<tailnet>/admin/master/console/#/homelab` · **All guides:** [[Homelab UI guides]]

## 1. Add a person
1. Create the account in the group `homelab-users` (Tasker, Kitchen, the portal, the supervisor) or `homelab-admins` (every role): [[Homelab - Manage accounts#1. Create an account]].
2. Check: at first sign-in on `https://homelab.<tailnet>` they set their password and TOTP, then see the pages their group opens.

## 2. Give or take a page
1. In Keycloak's admin console, realm `homelab` → **Users** → the person → **Role mapping** → **Assign role** → the page's role (for example `app:kitchen`); to take it back, select it → **Unassign**.
2. Check: their next token carries it, within 5 minutes or at their next sign-in; the page appears in their menu (or disappears, and its address sends them home).

A role given by hand lives in Keycloak's database. To give it to everyone in a group for good, add it to the group's roles in homelab-infra (`userRoles` in `gitops/local/keycloak/values.yaml`) and deploy: the realm is applied as code at every sync.

## 3. Make a new page grantable
1. In homelab-infra's apps registry, give the page's app a `role` (for example `app:travel`): it becomes a realm role, and `homelab-admins` get it ([[Homelab - Add an app]]).
2. In homelab-ui, on the page's feature: `access: '<role>'`; on its route: `canMatch: [requireAccess('<role>')]`.
3. Deploy both ([[Homelab - Deploy a change]], [[Homelab - Release an app]]).
4. Check: a member of `homelab-admins` sees the page; a person without the role doesn't, and the app answers them `403`.

## 4. Install it on an iPhone
1. On the iPhone, open the homelab in Safari and sign in.
2. **Share** → **Add to Home Screen** → **Add**.
3. Check: the Homelab icon opens full screen, on Home.

## If it goes wrong
- A page stays hidden after granting: sign out and in again (forces a new token).
- 403 on a page's data: the person's token lacks the app's role, or the app checks another role than the page asks for.

## Why it works
- [[Homelab UI decisions]] (2026-11-15) — one realm role per page, two locks: the page's guard and the app's own check.
- [[Homelab gateway and sign-in]] — groups, roles, tokens.
