---
type: path
track: Projects
time: ~4 h
projects: ["[[Homelab]]"]
tags: [path, project]
updated: 2026-12-20
---

# Project - Ship and investigate

> **Goal:** ship a real change through the whole platform, then use the signals to prove it works.
> **Before:** [[Path - Shipping changes]] · [[Path - Seeing inside]]. **Then:** [[Project - Build a service]]. **All paths:** [[Paths]]

## The task
Add a dashboard to Grafana, as code: **restarts per pod in the last 24 h**.
1. Build the panel in Grafana with `sum by (namespace, pod) (increase(kube_pod_container_status_restarts_total[24h]))` (from kube-state-metrics); check the numbers against the RESTARTS column of `kubectl --context homelab get pods -A`.
2. Export the dashboard JSON. Add it to the `observability` chart as a ConfigMap labelled `grafana_dashboard: "1"`: Grafana's sidecar loads every such ConfigMap, in any namespace.
3. `make check`, a pull request to develop, then develop to main: the release workflow tags it, and Argo CD deploys the tag ([[Homelab - Deploy a change]]).
4. Prove it: Slack says `Deployed homelab-infra <tag>`; `make show-versions` shows the tag; the dashboard is still there after `make restart APP=kube-prometheus-stack-grafana` (it came from git, not from Grafana's database).

## Then investigate
Pick the pod with the most restarts. Using only metrics, logs, Headlamp and `kubectl describe`, write three sentences: what restarted it (OOMKilled? a failing probe? a deploy?), when, and whether it matters.

## Reward
You've used every platform skill in one go: git as the source of truth, the release train, the dashboards as code, and the signals. Log it in a [[Log]] entry with the diff you shipped.
