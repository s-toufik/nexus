---
type: log
date: 2026-12-06
projects: ["[[Kitchen Atelier]]", "[[Homelab UI]]", "[[Homelab]]"]
tags: [log, kitchen, grafana]
---

# 2026-12-06 Every ingredient source, one page at a time

## What we did
- **One paged view for every source.** kitchen-atelier 0.5.0 replaces the list and search use cases with `BrowseIngredients`: `GET /v1/ingredients?q=…&source=…&limit=…&offset=…` pages through the picked sources by name, then continues into the store products, most scanned first. `source` repeats (`ciqual`, `custom`, `openfoodfacts`); without it the API keeps to the catalog, so the recipe autocomplete is unchanged.
- **Open Food Facts lists before you type.** With no query, the store products come most scanned first; a query reaches them from three letters.
- **homelab-ui 2.10.0** shows 50 rows a page for every source and every search, with the pager always there. The old 200-result search and the separate store search are gone. "Added here" now reads **Custom**.
- **An index for the browse:** migration `012` adds `kitchen.products (popularity DESC, name)`, so a page of the 848,959 products reads the index instead of sorting the table.
- **Grafana's MCP tools answered `401`.** The homelab's fresh start wiped Grafana's volume, and with it the `mcp` service account. The Secret `grafana-mcp` still held the old token. New scenario: [[Homelab - Run the LLM and agent#Give grafana-mcp a new token]].

## What I learned
- Paging across two tables: page the first by `LIMIT/OFFSET`, and once it runs out, page the second from `offset - count(first)`. One `count(*)` per page that crosses over, and every page holds exactly `limit` rows until the end.
- A list sorted by a column needs an index in that order, or every page sorts the whole table first.
- A token checked by another app lives in that app's data: wipe its volume and the Secret in Kubernetes still looks fine, while every call fails.

## Next
- [ ] On the server: `git pull`, `make migrate`, `make apply R=kitchen-atelier`, `make apply R=homelab-ui`, then Kitchen → Ingredients → Open Food Facts lists products.
- [ ] Give grafana-mcp a new token ([[Homelab - Run the LLM and agent#Give grafana-mcp a new token]]).
