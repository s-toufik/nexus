---
type: log
date: 2026-12-05
projects: ["[[pycraftcore]]", "[[Kitchen Atelier]]", "[[Homelab UI]]", "[[Agent runtime]]", "[[Agent toolbox]]", "[[Homelab]]"]
tags: [log, telemetry, kitchen]
---

# 2026-12-05 Clean exits and ingredient sources

## What we did
- **Jobs exit cleanly again.** OpenTelemetry 1.46 calls each log processor's `shutdown(timeout_millis=…)`. pycraftcore's request-id processor took no argument, so every job raised a `TypeError` at exit: Kubernetes counted the run as failed and retried it, and the batch processor registered after it never flushed, so the last log lines were lost. pycraftcore 7.1.1 implements the 1.46 interface and requires OpenTelemetry 1.46; a test shuts the provider down through the SDK and checks the buffered record is exported.
- **The apps run on it:** agent-runtime 2.4.6, agent-toolbox 1.3.4, kitchen-atelier 0.3.7.
- **The products refresh speaks up and gets more time.** The first full Open Food Facts import (more than 13 GB, about an hour) logged only at its start and end, and the CronJob's default 1-hour deadline could kill it halfway. It now logs every 100,000 products saved, and `refresh-products` allows 4 hours.
- **Ingredients by source.** kitchen-atelier 0.4.0 takes `source=` on `GET /v1/ingredients`, for the list and the search. homelab-ui 2.9.0 has a **Source** list on the Ingredients page: CIQUAL, Added here, Open Food Facts. Open Food Facts searches the store products only and asks for three letters first.
- **The Ingredients and Recipes pages scroll on wide screens again** (homelab-ui 2.9.0).
- `versions.yaml`: kitchenAtelier 0.4.0, agentRuntime 2.4.6, agentToolbox 1.3.4, homelabUi 2.9.0.

## What I learned
- A processor that raises at shutdown stops the chain: whatever comes after it never runs. A change to a dependency's abstract method shows up only at exit, where no request test looks.
- A full import that dies at its deadline leaves a partial catalog, and the next run reads only the daily changes since its latest product: run it once with `--full` ([[Kitchen Atelier - Refresh the ingredient catalog]]).
- A scrolling element needs a bounded height all the way up. An Angular component's host is `display: inline` unless its styles say otherwise, so a page whose host has no `:host` rule grows with its content, and the shell's `overflow: hidden` clips it ([[Flexbox scroll containers]]).
- Filter a paged list where the pages are cut: filtering the 50 rows in hand would show short pages and hide matches on later ones.

## Decisions
- [[pycraftcore decisions]]: the telemetry extra requires OpenTelemetry 1.46.
- [[Kitchen Atelier decisions]]: filter by source in the API; a full product import gets 4 hours.

## Next
- [ ] `make apply` on the server, then check that `refresh-ingredients` completes on its first try.
- [ ] If the last `refresh-products` run ended with `DeadlineExceeded`, run it once with `--full`.
- [ ] Once redeployed, recapture the homelab-ui screenshots that show live data: Status, Metrics targets, Pipeline, Control center, Map. The Kitchen ingredients samples (desktop and phone) already show the Source list.
