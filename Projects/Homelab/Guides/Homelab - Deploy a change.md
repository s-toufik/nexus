---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-18
---

# Homelab - Deploy a change

> Change the platform itself, try it, and release it.

**Where:** your Mac, in homelab-infra · **All guides:** [[Homelab guides]]

## 1. Make the change
1. Branch: `git switch develop && git pull && git switch -c feature/<name>`
2. Change the files the [[Homelab change cookbook]] names.
3. Run every check:
   - `make check`
   - raw: `make lint && make render && kubeconform -strict -summary -kubernetes-version 1.37.0 -ignore-missing-schemas -schema-location default -schema-location 'https://raw.githubusercontent.com/datreeio/CRDs-catalog/main/{{.Group}}/{{.ResourceKind}}_{{.ResourceAPIVersion}}.json' .cache/render && uv run python tools/policy.py tailscale/policy.hujson`
4. Open a pull request to develop and merge it when CI passes: `gh pr create --base develop`

## 2. Try it on the cluster
1. Deploy develop:
   - `make pin VERSION=develop`
   - raw: `cd ansible && uv run ansible-playbook playbooks/pin.yml -e 'cluster_bootstrap_revision=develop'`
2. For a server change: `make servers` (raw: `cd ansible && uv run ansible-playbook playbooks/servers.yml`). For an OpenBao change: `make openbao` (raw: `cd ansible && uv run ansible-playbook playbooks/openbao.yml`).
3. Check: `make status` → everything `Synced` and `Healthy` at develop's commit.

## 3. Release it
1. Bump `version` in `pyproject.toml` for anything beyond a fix, then `uv lock`.
2. Open the release pull request and merge it when CI passes: `gh pr create --base main --head develop --title "Release <X.Y.Z>"`
3. Follow the newest release again:
   - `make unpin`
   - raw: `cd ansible && uv run ansible-playbook playbooks/pin.yml -e 'cluster_bootstrap_revision=*'`
4. Check: `kubectl --context homelab -n argocd get application homelab -o jsonpath='{.status.sync.revision}'` → the new tag's commit.

## If it goes wrong
- CI fails: run `make check` locally and fix what it names.
- The release broke something: [[Homelab - Roll back]].

## Why it works
- [[Homelab deployment]].
