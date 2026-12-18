---
type: guide
project: "[[Homelab UI]]"
tags: [guide, homelab-ui]
updated: 2026-12-18
---

# Homelab UI - Run, test and build

> Run the UI on your Mac, run every check, build the static files or an image, and set up the pre-commit hooks.

**Where:** on your Mac, in `homelab-ui` · **All guides:** [[Homelab UI guides]]

## Every command

| To… | make | Raw command |
|---|---|---|
| Install dependencies | `make install` | `npm ci` |
| Dev server at `http://localhost:4200`, its `/api` and `/config.json` proxied to `HOMELAB_URL` | `HOMELAB_URL=https://homelab.<tailnet> make start` | `HOMELAB_URL=https://homelab.<tailnet> npm start` |
| Format every file | `make format` | `npm run format` |
| Every check CI runs | `make check` | `npm run format:check`, `npm run lint`, `npm run typecheck`, `npm run test:ci` |
| Production build to `dist/homelab-ui` | `make build` | `npm run build` |
| Local image | `make image` | `docker build -f devops/docker/Dockerfile -t homelab-ui:local .` |
| Every target | `make help` | |

`make start` serves the page on your Mac and sends its `/api/…` calls and `/config.json` to the homelab you name, through the dev server's proxy (`proxy.conf.mjs`). The realm accepts `http://localhost:4200` as a redirect, so you sign in with your own account and the apps answer as they do in production, with your roles. Run it from a device on the tailnet.

## Try it against an app on your Mac

To try a page against an app running on your own machine, add its path to `proxy.conf.mjs` before `/api`, pointing at `http://localhost:<port>` (for example `/api/kitchen` → `http://localhost:8002`, with a `pathRewrite` that drops the prefix, or the app's `APP_ROOT_PATH`). The app must accept the homelab realm's tokens (`OIDC_*`). Don't commit these edits.

## Set up the pre-commit hooks (once)

`.pre-commit-config.yaml` runs typecheck, format-check, and tests before each commit and push. `pre-commit` itself is a standalone tool, not an npm package, so install it once, globally:

```bash
pipx install pre-commit   # or: brew install pre-commit / pip install pre-commit
```

Then wire it into this repo (or just run `make hooks`):

```bash
pre-commit install --hook-type pre-commit --hook-type pre-push
```

Run it manually against everything at any time:

```bash
pre-commit run --all-files
```

## Why it works
- [[Homelab UI structure]] — what `make start` talks to, and how the page signs in.
- [[Angular]] · [[Unit tests and test doubles]] · [[Pre-commit hooks]]
