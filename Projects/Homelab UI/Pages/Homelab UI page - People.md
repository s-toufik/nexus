---
type: architecture
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page]
updated: 2026-12-06
---

# Homelab UI page - People

> **Route** `/people`, `/people/new`, admins only · **reads/writes** Keycloak's admin API, through the gateway · **code** `src/app/features/people/`
> Every account beside the pages it can reach, as switches; add a person with a temporary password, reset one, or remove an account.

![[Homelab UI - People.webp]]

## What is what
| # | What | What it tells you, what it does |
|:-:|---|---|
| 1 | A person's card | Name, and a one-line summary: `Admin · you` for your own admin account, `Admin · everything` for another admin, the pages granted (or "No pages yet"), or `Disabled`. Click to open it on the right. **+ Add** starts a new account (`/people/new`). |
| 2 | Detail header | Full name, username, and when the account was created. |
| 3 | Admin note | For an admin's own card: a reminder that admins can reach every page, and that the admin role itself is only given or taken on the server — `make user-admin ACCOUNT=<username>` — never from this page. |

## For a non-admin account
The card instead lists every page as a switch, grouped **Assistants** / **Apps** / **Tools** (`PAGE_GROUPS`, `person.ts`); toggling one adds or removes that Keycloak role on the spot. **Reset password** generates a new temporary one, shown once with a copy button, and the account must set its own password at next sign-in (Keycloak's `mustSetPassword` flag — the UI never sees the real one chosen after that). **Remove** needs a second click to confirm before it deletes the account.

## Use it to
Give a family member exactly the pages they need — Kitchen for everyone, Map and Kubernetes for nobody but admins — without touching Keycloak directly, and hand them a first password they'll be asked to replace.

## How it works
Every change — toggling a role, resetting a password, creating or removing an account — calls Keycloak's admin REST API through the gateway (`keycloak-people.ts`), the same account-management rights [[Homelab UI page - Account|Account]] uses for its own profile, just with admin scope. `peopleError()` (`person.ts`) turns a raw HTTP failure into the same few plain sentences the rest of the app uses for this API: a 403 means the admin role itself is missing Keycloak's account-management rights (`make apply R=keycloak`), a 409 means the username or email is already taken, a 404 usually means the gateway's own route to Keycloak needs reapplying.

**Add a person** is a short wizard (`new-person-page.ts`): username (suggested from the first name, editable), first/last name and email, then which pages to grant, then the generated password shown once. The admin role itself is never one of the toggles here — by design, it's a server-side step, not a UI click.

## Try it
1. 👀 Click **+ Add**, type a first name → the username field auto-fills a slug from it if you haven't typed one yet.
2. ✋ Toggle a page for an existing account → the switch updates immediately; check with that person that the page now appears in their own sidebar.

Back to [[Homelab UI pages]].
