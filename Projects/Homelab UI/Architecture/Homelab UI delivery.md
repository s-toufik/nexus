---
type: architecture
project: "[[Homelab UI]]"
order: 5
tags: [homelab-ui, architecture, delivery]
updated: 2026-12-24
---

# Homelab UI delivery

> `npm run build` makes the static files of the three apps; a two-stage Dockerfile puts them in one unprivileged nginx image, at `/`, `/tasker/` and `/kitchen/`; CI checks, builds and on a tag publishes the image and a Helm chart of the same version; the homelab deploys that version.

Previous: [[Homelab UI Tasker]] · Back: [[Homelab UI]]

**Do it:** [[Homelab UI - Run, test and build]] · [[Homelab UI - Release a version]]

## The image
```text
FROM --platform=$BUILDPLATFORM node:24-alpine AS builder   # build on the builder's own CPU
  npm ci && npm run build                                   # → dist/portal, dist/tasker, dist/kitchen
FROM ghcr.io/nginx/nginx-unprivileged:1.30-alpine           # the runtime: no Node at all
  apk upgrade; COPY dist/portal/browser  → /usr/share/nginx/html
               COPY dist/tasker/browser  → /usr/share/nginx/html/tasker
               COPY dist/kitchen/browser → /usr/share/nginx/html/kitchen
  default.conf.template, 40-portal-files.sh; port 8080
```
- **Multi-stage**: the final image has nginx and static files only — small, few vulnerabilities ([[Container image]]).
- **`--platform=$BUILDPLATFORM`**: static files are the same for every CPU, so they're built natively even on an Apple-silicon Mac; the release builds the image for `linux/amd64`, the servers' CPU.
- **Unprivileged nginx** listens on 8080 as uid 101; the chart adds `readOnlyRootFilesystem` and writable `/tmp` and `/etc/nginx/conf.d` ([[Pod security context]]).
- **`default.conf.template`**: nginx fills it from the environment at start, so one image serves any homelab. `/tasker/` and `/kitchen/` fall back to their own `index.html`, `/` to the portal's; `/healthz` answers the probes; the Content-Security-Policy allows calls only to the page's origin and the issuer; hashed files are cached for a year, `index.html` never.
- **`40-portal-files.sh`** runs before nginx and writes the settings as files in `/tmp/portal/`, served as they are: `/config.json` (`OIDC_ISSUER`, `OIDC_CLIENT_ID`), `/platform.json` (`PORTAL_LINKS`) and `/map.json` (`PORTAL_MAP`). A missing issuer or client id stops the start at once; no character in the values can change nginx's configuration ([[Homelab UI decisions]]).

## CI
`.github/workflows/ci.yml` calls the shared `ci-workflows`: `node.yml` runs every check `make check` runs (prettier, eslint, `tsc`, the tests); on a tag, `release.yml` builds, scans and signs the image `ghcr.io/<owner>/homelab-ui`, bakes `devops/helm/values.yml` into kube-charts' `app` chart, and for a release asks homelab-infra to deploy it ([[CI with GitHub Actions]], [[Git flow]]).

## How it runs on the homelab
`devops/helm/values.yml`: one replica, port 8080, startup, readiness and liveness on `/healthz`, 10m CPU and 32 Mi requested, 128 Mi at most. The portal Ingress sends `/` to it and `/api/<app>` to the apps ([[Homelab gateway and sign-in]]); it can scale out because it has no volume.

## Edge cases
- **A fix ships as a new patch version**, never under a tag that already exists: Git refuses to push an existing tag without force, and a moved tag would leave caches serving the old image ([[Homelab - Release an app]]).
- **Browser cache**: after a deploy, Cmd+Shift+R.

## Check yourself
1. Why does the final image contain no Node.js?
> [!success]- Answer
> Node is only needed to build: the result is static files that nginx serves. Multi-stage builds keep Node in the builder stage, so the runtime image is smaller, has fewer packages to patch, and gives an attacker no Node to run.
2. What does `$BUILDPLATFORM` change for an image built on a Mac?
> [!success]- Answer
> The builder stage runs on the Mac's own CPU (arm64) natively instead of under emulation. Its static files are the same for every CPU, so they're copied into an nginx of the target platform, `linux/amd64` for the servers, which would otherwise fail with `exec format error`.

## Go further
- [Docker: multi-platform builds](https://docs.docker.com/build/building/multi-platform/).
- [Angular: deployment](https://angular.dev/tools/cli/deployment).
