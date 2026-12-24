---
type: log
date: 2026-12-24
projects: ["[[Homelab]]", "[[Homelab UI]]"]
tags: [log, homelab, homelab-ui, nginx]
---

# 2026-12-24 Platform page crash on an apostrophe

## What we did
- **homelab-infra 2.4.0 is deployed**: Kafka UI, Headlamp and the consoles answer at their own addresses, and every application is synced and healthy.
- **The Platform page still showed the old links.** The new homelab-ui pod stopped at start with `nginx: [emerg] unexpected ":"`: a link description held an apostrophe, and nginx returned `PORTAL_LINKS` inside a quoted string. The old pod kept serving.
- **homelab-ui 3.1.1 serves its runtime settings as files**: `40-portal-files.sh` writes `config.json` and `platform.json` to `/tmp/portal/` at start, and nginx serves them with `alias` ([[Homelab UI decisions]]).
- Checked: the script with the cluster's own values (`platform.json` byte for byte the variable, `config.json` the same as the live one, a missing variable stops the start), and `make check` (387 tests).

## What I learned
- [[Container image]]: settings that arrive as environment variables are data; writing them to a file at start keeps them out of the server's configuration language.

## Next
- [x] The fix shipped in homelab-ui 4.0.0 instead of a 3.1.1 ([[2026-12-24 Open WebUI chat, own Tasker and Kitchen apps, Map]]).
- [ ] `make unpin`, so the root application gets its label and Slack says `Deployed homelab-infra <vX.Y.Z>`.
- [ ] `make servers LIMIT=control_plane`, so Headlamp can call the API as you.
