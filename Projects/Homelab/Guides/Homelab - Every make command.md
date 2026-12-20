---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-20
---

# Homelab - Every make command

> Every target of homelab-infra's Makefile and the commands it runs.

**Where:** your Mac, in homelab-infra · **All guides:** [[Homelab guides]]

| Command | Raw command |
|---|---|
| `make deps` | `uv sync && uv run ansible-galaxy collection install -r ansible/requirements.yml -p ansible/collections` |
| `make servers [LIMIT=<host>]` | `cd ansible && uv run ansible-playbook playbooks/servers.yml [--limit <host>]` |
| `make bootstrap [REVISION=<ref>]` | `cd ansible && uv run ansible-playbook playbooks/bootstrap.yml -e 'cluster_bootstrap_revision=<ref or *>'` |
| `make openbao` | `cd ansible && uv run ansible-playbook playbooks/openbao.yml` |
| `make pin VERSION=<ref>` | `cd ansible && uv run ansible-playbook playbooks/pin.yml -e 'cluster_bootstrap_revision=<ref>'` |
| `make unpin` | `cd ansible && uv run ansible-playbook playbooks/pin.yml -e 'cluster_bootstrap_revision=*'` |
| `make kubeconfig` | `tailscale configure kubeconfig homelab-api && kubectl config rename-context homelab-api.<tailnet> homelab` |
| `make status` | `kubectl --context homelab get nodes`, then the applications with their sync, health and revision |
| `make show-versions` | `kubectl --context homelab -n argocd get applications -o json \| uv run python tools/versions.py` |
| `make deploy APP=<chart> VERSION=<v>` | `gh workflow run promote.yml -R <owner>/homelab-infra -f app=<chart> -f version=<v>` (a snapshot or a rollback; a release tag deploys itself) |
| `make login` | `BAO_ADDR=https://bao.<tailnet> bao login -method=oidc` |
| `make logs APP=<name> [LINES=<n>]` | `kubectl --context homelab get deployments,statefulsets,daemonsets,pods -A --field-selector metadata.name=<name>`, then `kubectl --context homelab -n <namespace> logs <kind>/<name> --all-containers --prefix --tail=200 -f` |
| `make restart APP="<name> …" [TIMEOUT=<d>]` | for each name: `kubectl --context homelab get deployments,statefulsets,daemonsets -A --field-selector metadata.name=<name>`, then `kubectl --context homelab -n <namespace> rollout restart <kind>/<name>` and `kubectl --context homelab -n <namespace> rollout status <kind>/<name> --timeout=180s`; names the ones not back |
| `make secret-set SECRET=<path> KEYS="…"` | `bao token lookup`, asks each value, then `bao kv put -mount=kv -cas=0 <path> …` (new path) or `bao kv patch -mount=kv <path> …` (existing path) |
| `make secret-rotate SECRET=<path> [KEY=<key>]` | `bao token lookup`, then `bao kv patch -mount=kv <path> <key>=<40 random characters>` |
| `make user-add USER=<name> GROUP=<group>` | `yq` builds the account with its temporary password; `kcadm.sh create users -f -` in the Keycloak pod reads it on stdin |
| `make user-disable USER=<name>` | `kcadm.sh update users/<id> -s enabled=false` in the Keycloak pod |
| `make user-delete USER=<name>` | `kcadm.sh delete users/<id>` in the Keycloak pod |
| `make kafka-consume TOPIC=<t> APP=<app>` | `kafka-console-consumer.sh` in `kafka-combined-0` with the app's SCRAM credentials |
| `make render` | `uv run python tools/render.py --registry ghcr.io/<owner>` |
| `make lint` | yamllint, ansible-lint, ruff, ty, `helm lint` of every chart |
| `make validate` | `make render`, kubeconform on `.cache/render`, `uv run python tools/policy.py tailscale/policy.hujson` |
| `make check` | `make lint` and `make validate` |

## If it goes wrong
- A target says a variable is required: give it, as in the left column.

## Why it works
- [[Homelab guides]].
