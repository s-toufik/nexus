---
type: concept
domain: Delivery
level: beginner
tags: [concept, delivery]
updated: 2026-12-18
---

# YAML and templating

> **YAML** is the configuration format of Kubernetes, Helm, Argo CD, Ansible, CI and our services: indentation-based maps and lists. **Templating** (Go templates in Helm, Jinja2 in Ansible, `${oc.env:…}` in OmegaConf) fills values into it before it's used.

## How it works
```yaml
env:                     # a map
  LOG_LEVEL: INFO
ports:                   # a list of maps
  - { name: http, port: 8000 }
args: [--transport=sse]  # flow style list
```
- **Gotchas:** indentation is structure; `yes`/`no`/`on` may become booleans and `0123` octal — quote strings (`"0123"`); a tab breaks it.
- **Go templates:** `{{ index .Values.global.images "grafana-mcp" }}`, `{{- if .Values.persistence }}…{{- end }}`, `{{ toYaml .Values.args | nindent 12 }}`; `-` trims whitespace; `nindent` indents a block.
- **Two passes with `tpl`:** homelab-infra's `gitops/values/<component>.yaml` files are themselves templates. The gitops chart renders them with `tpl`, so `externalUrl: https://grafana.{{ .site.tailnet }}` gets the tailnet's name before Argo CD hands the values to the third-party chart ([[GitOps and Argo CD]]).
- **OmegaConf:** `${oc.env:WEB_DOCS,false}` reads an env variable with a default; `${connector.weather}` points at another entry ([[pycraftcore configuration]]).
- `make render` in homelab-infra writes what every chart really renders to `.cache/render` — debug the output, not the template.

## In our projects
`gitops/values.yaml`, `gitops/values/` and every chart of `gitops/local/` in homelab-infra; the inventory and roles of its `ansible/`; `devops/helm/values.yml` and `config/` in every Python service.

## Check yourself
1. Why quote `"0640"` in a k3s config?
> [!success]- Answer
> Unquoted, YAML reads `0640` as a number, and some parsers read a leading zero as octal (416) or as decimal 640. Quoted, it stays the text `"0640"`, the file mode you meant.
2. What does `nindent 8` do, and when do you need it?
> [!success]- Answer
> It starts a new line and indents every line of the value by 8 spaces. You need it when you insert a multi-line block (a file, a list of env vars) inside YAML at some depth, so the block lands at the right indentation.

## Go further
- [Helm: chart template guide](https://helm.sh/docs/chart_template_guide/), [YAML: the Norway problem](https://hitchdev.com/strictyaml/why/implicit-typing-removed/).
