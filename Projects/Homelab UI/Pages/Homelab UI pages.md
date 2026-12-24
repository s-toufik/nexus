---
type: index
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page, index]
updated: 2026-12-24
---

# Homelab UI pages

> Every page of [[Homelab UI]], one note each: what each part is, what the page is for, how it works underneath, and something to try.
> The pictures mask the domain, addresses and personal data (`<tailnet>`, `<server>`, `you@example.com`); some are sample data, and say so. Most were taken before 4.0, and the notes say what changed since.

## The apps and their pages
Each app has its own sidebar; **Homelab** leads back to the portal. Each person sees only what their roles open:

| App | Address | Pages | Opened by |
|---|---|---|---|
| Portal | `https://homelab.<tailnet>/` | [[Homelab UI page - Center\|Center]], [[Homelab UI page - Today\|Today]], [[Homelab UI page - Platform\|Platform]], [[Homelab UI page - Map\|Map]], [[Homelab UI page - Appearance\|Appearance]] | being signed in; some Platform cards `homelab-admins` |
| Tasker | `/tasker/` | [[Homelab UI page - Tasker\|Editor, Workflows, Events, Admin]] | `app:tasker`; Admin also `homelab-admins` |
| Kitchen | `/kitchen/` | [[Homelab UI page - Kitchen\|Atelier, Recipes, Ingredients]] | `app:kitchen` |
| Chat | `https://chat.<tailnet>` | [[Homelab UI page - Chat\|Chat]] (Open WebUI) | `homelab-users` or `homelab-admins`; each agent `agent:<name>` |

Appearance is in every app, and the choice is the same in all of them.

## Which page answers which question
| You want to know… | Go to | Then |
|---|---|---|
| What's today, and where are my apps? | [[Homelab UI page - Today\|Today]] | the app's card |
| Get anywhere fast | [[Homelab UI page - Center\|Center]] | ⌘K also finds a page or app |
| Do it for me, explain this | [[Homelab UI page - Chat\|Chat]] | pick the agent as the model |
| Repeat a check without me | [[Homelab UI page - Tasker\|Tasker]] | Events, for its notifications |
| What's for dinner? Scale a recipe, check its macros? | [[Homelab UI page - Kitchen\|Kitchen]] | [[Kitchen Atelier]] |
| Open Argo CD, Headlamp, Grafana, Prometheus, Kafka UI, OpenBao or Keycloak | [[Homelab UI page - Platform\|Platform]] | [[Homelab - Open a platform UI]] |
| Report something broken, or an idea | [[Homelab UI page - Platform\|Platform]] → the card's **Issues** | the repository's GitHub issues |
| What calls what? What does this change touch? | [[Homelab UI page - Map\|Map]] | [[Homelab - Add an app]] |
| Change the theme or the Center style | [[Homelab UI page - Appearance\|Appearance]] | |
| Is the homelab healthy? What did a service log? | Grafana, at `https://grafana.<tailnet>`; Headlamp for the cluster | [[Homelab - Use observability]] |
| My password, my sessions, who has access | Keycloak's account console and admin console | [[Homelab - Manage accounts]] |

## How every page works
Every page is a lazy-loaded *feature* of its app (`projects/<app>/src/app/features/<feature>/`) that calls its backend on the same HTTPS origin, `/api/<app>/…`, with the signed-in person's access token as `Authorization: Bearer`. The portal Ingress routes the path to the app; the app checks the token and its role ([[Homelab UI structure]], [[Homelab gateway and sign-in]]). A page the person's roles don't open isn't in the menu; an app they may not use says which role opens it. Each scenario, stage by stage: [[Homelab - What happens when you use the portal.excalidraw]].

## A first tour, 15 minutes
1. [[Homelab UI page - Center]] and [[Homelab UI page - Today]] — fly to a constellation, then open an app.
2. [[Homelab UI page - Chat]] — ask the supervisor *"Compute 2 to the power of 20 with Python"*, watch its thinking.
3. [[Homelab UI page - Map]] — pick `chat-bridge`, then an agent, then `llm`.
4. [[Homelab UI page - Tasker]] — build a manual workflow with a Code card and run it.

This is also lesson 2 of [[Path - Tour of Homelab UI]].
