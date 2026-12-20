---
type: log
date: 2026-12-20
projects: ["[[Homelab]]"]
tags: [log, homelab, delivery, argo-cd]
---

# 2026-12-20 Deployment messages, versions and restart

## What we did
- **A Slack message for every deployed version** (homelab-infra 2.3.0): Argo CD Notifications posts `Deployed <app> <version>` for every app (label `homelab/kind=app`, trigger `on-deployed`) and `Deployed homelab-infra <tag>` for the root application (label `homelab/kind=root`, trigger `on-released`), once per revision, after it is synced and healthy. The webhook comes from `alerting` `slackWebhook` through the ExternalSecret `argocd-notifications-secret`.
- **`make show-versions`** prints every application with its version (a chart version, or the homelab-infra tag at its commit), sync, health and images (`tools/versions.py`).
- **`make restart APP="<name> …"`** restarts each Deployment, StatefulSet or DaemonSet by name, waits for it, and names the ones that did not come back.
- **The docs now say that a release tag deploys itself:** an app's release workflow starts homelab-infra's promote workflow; `make deploy` is for snapshots and rollbacks ([[Homelab - Release an app]]).
- Drawing: [[Homelab - Deploy notifications, versions and restart.excalidraw]]. Decisions: [[Homelab decisions]].

## What I learned
- [[GitOps and Argo CD]]: Argo CD Notifications subscribes by label selector; `oncePer` with the synced revision sends one message per version, and the controller records it in an annotation of the application.

## Next
- [ ] Merge `feature/deploy-notifications-versions-restart` into develop, release 2.3.0, then `make unpin` once so the root application gets its label.
