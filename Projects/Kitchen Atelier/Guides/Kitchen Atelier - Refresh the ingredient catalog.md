---
type: guide
project: "[[Kitchen Atelier]]"
tags: [guide, kitchen-atelier]
updated: 2026-12-18
---

# Kitchen Atelier - Refresh the ingredient catalog

> Re-download ANSES's CIQUAL table and write only what changed, or import Open Food Facts' store products. Both run on their own in the homelab (CIQUAL on Monday 04:00, products every night at 05:30); this is for running them by hand.

**Where:** on your Mac, in `kitchen-atelier`, or against the homelab with `kubectl` · **All guides:** [[Kitchen Atelier guides]]

## 1. By hand, locally
1. `make refresh_ingredients`
2. Check the log: rows written; a second run right after should write 0.

## 2. On the homelab, out of schedule
1. Find the CronJob's last runs: `kubectl --context homelab -n apps get jobs | grep kitchen-atelier`
2. Trigger one now: `kubectl --context homelab -n apps create job --from=cronjob/kitchen-atelier-refresh-ingredients kitchen-refresh-manual`
3. Check: `kubectl --context homelab -n apps logs job/kitchen-refresh-manual`
4. Remove it: `kubectl --context homelab -n apps delete job kitchen-refresh-manual`

## 3. Change the schedule or the dataset URL
1. Edit `kitchen-atelier`'s `devops/helm/values.yml`: `cronJobs.refresh-ingredients.schedule`, `CIQUAL_DATASET_URL`, or `CIQUAL_FALLBACK_DATASET_URL`.
2. Release a new version: the values are baked into the chart ([[Homelab - Release an app]]).

## 4. Store products, by hand
1. Locally: `make refresh_products` (daily changes) or `make refresh_products FULL=1` (the full export, about an hour)
2. Raw: `uv run python -m bootstrap.application.jobs.refresh_products --full`
3. Check the log: `Product catalog: 100000 products saved so far`, every 100,000, then `… products saved, … no longer listed removed`.

## 5. Store products, a full import on the homelab
1. Start a run of the CronJob with `--full` added to its command:
   `kubectl --context homelab -n apps create job kitchen-products-full --from=cronjob/kitchen-atelier-refresh-products --dry-run=client -o yaml | sed 's/^\( *\)- kitchen-atelier-refresh-products$/&\n\1- --full/' | kubectl --context homelab -n apps apply -f -`
2. Follow it: `kubectl --context homelab -n apps logs -f job/kitchen-products-full` → a progress line every 100,000 products.
3. Check it finished: `kubectl --context homelab -n apps get job kitchen-products-full` → `Complete`, within the 4 hours the CronJob allows.
4. Remove it: `kubectl --context homelab -n apps delete job kitchen-products-full`

## If it goes wrong
- A `refresh-products` run ended with `DeadlineExceeded`: the import stopped halfway, and the next nightly run reads only the daily changes since its latest product, so the catalog stays partial. Run section 5 once.
- `CIQUAL_DATASET_URL` points at the 2025 CIQUAL edition on Zenodo, one XML file per `{table}`. When a download fails, `HttpIngredientSource` retries `CIQUAL_FALLBACK_DATASET_URL` (the French 2020 Excel table, Zenodo record `4770600`) before giving up. A run that still fails means both are down; retry later.
- Don't point either URL at the *English* Ciqual export: its headers (`alim_nom_eng`, …) don't match [[Kitchen Atelier ingredients|`CiqualRowMapper`'s]] French column markers (`alim_nom_fr`, …), so nothing would map.
- A run writes far more rows than expected, or the mapper raises `CiqualFormatError`: ANSES changed the file's column layout; check `CiqualRowMapper`'s `_NUTRIENT_FIELDS`/`_TEXT_FIELDS` tables against the new header row before trusting the diff.
- `ModuleNotFoundError: No module named 'src'` from the job or from `kitchen-atelier-refresh-ingredients` run by hand, while the main app keeps serving fine (2026-11-19, fixed in 0.3.1): the Dockerfile's `PYTHONPATH` only had `/app/src`, not `/app`. `kitchen_container.py`'s `from src import (...)` resolved for the main app only by accident, because granian injects its own cwd into `sys.path`; any plain console-script entrypoint — the refresh job included — never got that and broke. Fix is `PYTHONPATH="/app:/app/src"`; if this resurfaces, that's where to look first.

## Why it works
- [[Kitchen Atelier ingredients]] — why this is a weekly bulk diff, not a live per-ingredient lookup.
