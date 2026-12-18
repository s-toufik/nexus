---
type: concept
domain: Delivery
level: intermediate
tags: [concept, delivery]
updated: 2026-12-18
---

# GitOps and Argo CD

> GitOps means the cluster's desired state lives in git, and a controller inside the cluster keeps making the cluster match it. Argo CD is that controller.

## Why it matters
- **One source of truth.** What runs is what git says, at a version you can name. No one needs to remember which command they ran from which laptop.
- **Drift heals itself.** A hand edit in the cluster is undone at the next sync.
- **Rollback is a git operation.** Point the controller at the previous version.

## How it works
- An **Application** says: render *this source* (a Helm chart or a folder of manifests, at a git revision) and apply it to *this namespace*. Argo CD compares the rendered objects with the live ones: **Synced** or **OutOfSync**. It also judges their state: **Healthy**, **Progressing** or **Degraded**.
- **Automated sync** applies differences on its own. **prune** deletes objects that left git, and **selfHeal** reverts hand edits.
- **App of apps.** One root Application renders other Applications, so the whole platform is one tree.
- **Sync waves** order the first sync. **Hooks** such as `PreSync` run Jobs before the rest, for example database migrations.
- **targetRevision** can be a branch, a commit, a tag, or a semver range like `*` (the newest tag).

## In our projects
- [[Homelab deployment]]: the root Application `homelab` renders the gitops chart at the newest `v*` tag of homelab-infra, which gives one Application per component and per app. Waves run from −50 (namespaces) to 15 (portal).
- [[kube-charts]]: each app's migrations are a `PreSync` hook, so a failed migration stops the rollout.
- `make pin VERSION=develop` points the root Application at a branch to try a change, and `make unpin` goes back to `*`.

## Pitfalls we met
- **CRDs arrive with their charts.** On the first sync, a custom resource can be applied before its CRD exists. `SkipDryRunOnMissingResource` and endless retries with backoff let it wait.
- **Deleting an Application deletes its resources** when it has Argo CD's finalizer. Data components leave the finalizer out (`keepOnDelete`).
- **`kubectl scale` is undone.** Change the replicas in git.

## Check yourself
1. Why does following a tag beat following the main branch?
> [!success]- Answer
> A tag names one immutable state, so you know exactly what runs and can return to it. A branch moves, and the same Application can show different code from one hour to the next. With every merge to main tagged, following the newest tag deploys just as fast.
2. An Application is Synced but Degraded. What does that tell you?
> [!success]- Answer
> Git and the cluster agree: everything declared was applied. But the objects aren't working, for example a pod that can't start or a custom resource reporting an error. Look at the resource's health message, not at git.

## Go further
- [Argo CD documentation](https://argo-cd.readthedocs.io/)
- [OpenGitOps principles](https://opengitops.dev/)
