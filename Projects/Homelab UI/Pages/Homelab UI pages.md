---
type: index
project: "[[Homelab UI]]"
tags: [homelab-ui, ui-page, index]
updated: 2026-12-18
---

# Homelab UI pages

> Every page of [[Homelab UI]], one note each: a screenshot with numbered markers, what each number is, what the page is for, how it works underneath, and something to try.
> The pictures mask the domain, addresses and personal data (`<tailnet>`, `<server>`, `you@example.com`); some are sample data, and say so. They were taken before 3.0 and still show the earlier sidebar.

## The sidebar
Pages are grouped by category, and each person sees only those their roles open:

| Group | Pages | Opened by |
|---|---|---|
| — | [[Homelab UI page - Center\|Center]] (`/`), [[Homelab UI page - Today\|Today]] | being signed in |
| AI | [[Homelab UI page - Assistant\|Assistant]], [[Homelab UI page - Agents\|Agents]] | being signed in; each agent answers only with its role `agent:<name>` |
| Automation | [[Homelab UI page - Tasker\|Tasker]] (Workflows, Events, Admin) | `app:tasker`; Admin also `homelab-admins` |
| Life | [[Homelab UI page - Kitchen\|Kitchen]] (Recipes, Ingredients) | `app:kitchen` |
| Platform | [[Homelab UI page - Platform\|Platform]], [[Homelab UI page - Issues\|Issues]] | being signed in; Issues `app:issues`, which every account has |
| — | [[Homelab UI page - Appearance\|Appearance]] | being signed in |

The [[Homelab UI page - Assistant|assistant]] also opens in a drawer beside any page.

## Which page answers which question
| You want to know… | Go to | Then |
|---|---|---|
| What's today, and what needs me? | [[Homelab UI page - Today\|Today]] | the card's page |
| Get anywhere fast | [[Homelab UI page - Center\|Center]] | ⌘K also finds a page or conversation |
| Do it for me, explain this | [[Homelab UI page - Assistant\|Assistant]] | Agents |
| Who's working, who's asking whom? | [[Homelab UI page - Agents\|Agents]] | Assistant |
| Repeat a check without me | [[Homelab UI page - Tasker\|Tasker]] | Events, for its notifications |
| What's for dinner? Scale a recipe, check its macros? | [[Homelab UI page - Kitchen\|Kitchen]] | [[Kitchen Atelier]] |
| Find an ingredient, or an old recipe by name? | [[Homelab UI page - Kitchen\|Kitchen]] → Ingredients or Recipes | |
| Report something broken | [[Homelab UI page - Issues\|Issues]] | |
| Open Argo CD, Headlamp, Grafana, Prometheus, Kafka UI, OpenBao or Keycloak | [[Homelab UI page - Platform\|Platform]] | [[Homelab - Open a platform UI]] |
| Change the theme, the Center style, the agent cast | [[Homelab UI page - Appearance\|Appearance]] | |
| Is the homelab healthy? What did a service log? | Grafana, at `https://grafana.<tailnet>`; Headlamp for the cluster | [[Homelab - Use observability]] |
| My password, my sessions, who has access | Keycloak's account console and admin console | [[Homelab - Manage accounts]] |

## How every page works
Every page is a lazy-loaded *feature* (`src/app/features/<feature>/`) that calls its app on the same HTTPS origin, `/api/<app>/…`, with the signed-in person's access token as `Authorization: Bearer`. The portal Ingress routes the path to the app; the app checks the token and its role ([[Homelab UI structure]], [[Homelab gateway and sign-in]]). A route the person's roles don't open isn't in the menu, and its guard sends them back. Each scenario, stage by stage: [[Homelab - What happens when you use the portal.excalidraw]].

## A first tour, 15 minutes
1. [[Homelab UI page - Center]] and [[Homelab UI page - Today]] — fly to a constellation, then read the briefing.
2. [[Homelab UI page - Assistant]] — ask *"Compute 2 to the power of 20 with Python"*, approve the plan.
3. [[Homelab UI page - Agents]] — watch the supervisor hand the work to an agent.
4. [[Homelab UI page - Tasker]] — build a manual workflow with a Code card and run it.

This is also lesson 2 of [[Path - Tour of Homelab UI]].
