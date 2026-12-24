---
type: repository
project: "[[Homelab]]"
repo: https://github.com/s-toufik/homelab-infra
language: YAML, Helm templates, Ansible, Python
status: active
tags: [repository, homelab]
updated: 2026-12-24
---

# homelab-infra

> Everything that builds and runs the [[Homelab]]: the Ansible roles for the servers, the gitops chart Argo CD deploys, the tailnet policy, and the workflows that release it.

## Layout
| Path | What it holds |
|---|---|
| `ansible/inventory/` | `hosts.example.yml` (the real `hosts.yml` is git-ignored), `group_vars/` for every server and per group |
| `ansible/playbooks/` | `servers`, `bootstrap`, `openbao`, `pin` |
| `ansible/roles/` | `base`, `firewall`, `power`, `tailscale`, `garage`, `k3s`, `cluster_bootstrap`, `openbao` |
| `gitops/values.yaml` | the components, the apps registry, the consoles registry, pod security |
| `gitops/versions.yaml` | third-party charts and images, kept current by Renovate |
| `gitops/values/` | one values file per third-party chart |
| `gitops/local/` | the homelab's own charts: `namespaces`, `tailscale-config`, `secret-store`, `postgres`, `kafka`, `keycloak`, `observability`, `openbao-backup`, `llm`, `mcp`, `portal`, `consoles`, `chat`, `lib` |
| `gitops/releases/` | one version file per app chart |
| `tailscale/policy.hujson` | the tailnet policy |
| `tools/` | `render.py` renders everything as Argo CD would; `policy.py` checks the policy; `versions.py` prints what `make show-versions` shows |
| `.github/workflows/` | `check`, `release`, `promote` |

## How it runs
- `make servers`, `make bootstrap` and `make openbao` from the Mac ([[Homelab - Build the homelab from zero]]).
- From then on, Argo CD deploys the newest tag ([[Homelab deployment]]).

## How it's released
- Pull requests to develop, then develop to main. The release workflow applies the tailnet policy, tags the `pyproject.toml` version or the next patch, and merges main back into develop.
- Deployment pull requests from the Promote workflow are releases too. An app's release tag starts that workflow by itself.

## Knowledge it uses
- [[Ansible]], [[GitOps and Argo CD]], [[Helm]], [[OpenBao and External Secrets]], [[Tailscale Kubernetes operator]], [[CI with GitHub Actions]]
