---
type: project
status: active
started: 2026-10-30
repos: [homelab-infra, kube-charts, ci-workflows, homelab-ui, agent-runtime, agent-toolbox, kitchen-atelier, tasker-service, notification-service, portal-service, chat-bridge]
tags: [project, homelab, kubernetes]
updated: 2026-12-26
---

# Homelab

> Two small machines at home run a production-shaped platform: one Kubernetes cluster that Argo CD keeps in step with git, secrets in OpenBao, one sign-in for everything, databases, Kafka, metrics, logs and traces, local LLMs and a team of agents. It is reachable only from your own tailnet.

## In one picture
![[Homelab.canvas]]

![[Homelab - Servers, cluster and placement.excalidraw]]

![[Homelab - Components, data and delivery.excalidraw]]

## Why it exists
- **To run your own projects** ([[Tasker]], [[Kitchen Atelier]], the agents, the [[Homelab UI]]) on infrastructure you own, built from the same blocks companies use.
- **To learn by operating it.** Every piece is something a senior engineer is expected to understand: configuration management, GitOps, secret management, single sign-on, operator-run data services, an observability pipeline, a zero-trust network. Running them yourself is the fastest way to know them.

## What it does, in six sentences
1. [[Ansible]] configures two Ubuntu servers from the Mac over [[Tailscale]]: the **control plane** (a mini PC) and the **worker** (a laptop).
2. They form one [[k3s]] cluster whose nodes talk only through the tailnet. A taint keeps the control plane for what delivers, holds secrets and watches.
3. [[GitOps and Argo CD|Argo CD]] deploys the newest release tag of homelab-infra: every platform component and every app is one Application rendered from one chart.
4. Every credential lives in [[OpenBao and External Secrets|OpenBao]], generated in the cluster when it can be, and copied into the Kubernetes Secrets each pod reads.
5. The [[Tailscale Kubernetes operator]] turns each Ingress into a tailnet address with a certificate. Keycloak signs people in, each app checks the token's role, and every platform UI (Argo CD, Grafana, OpenBao, Headlamp, Kafka UI, Prometheus, Alertmanager, Alloy, llama-swap) and the chat, Open WebUI, ask for Keycloak too.
6. Prometheus, Loki and Tempo keep the metrics, logs and traces, and Alertmanager tells you when something breaks. Backups go to [[Object storage and Garage|Garage]] on both servers.

## How it's built
| Part | Repository | Role |
|---|---|---|
| The platform | [[homelab-infra]] | Ansible roles, the gitops chart, the tailnet policy, the workflows, the `make` commands |
| The base chart | [[kube-charts]] | the `app` chart every app's chart is built on |
| The shared CI | [[ci-workflows]] | the check and release workflows every repository calls; a release asks homelab-infra to deploy it |
| The front door | [[Homelab UI]] | the portal at `/` with Tasker and Kitchen, and the chat (Open WebUI and [[chat-bridge]]) at `ai.<tailnet>` |
| The agents | [[Agent runtime]], [[Agent toolbox]] | a supervisor and specialists, and the tools they call |
| The apps | [[Tasker]], [[Notification service]], [[Kitchen Atelier]], [[portal-service]], [[chat-bridge]] | each declared once in the apps registry, which also draws the portal's Map |

## Read it in this order
1. [[Homelab servers]] — the machines and what Ansible guarantees on them.
2. [[Homelab cluster and network]] — one cluster over Tailscale, and where each pod runs.
3. [[Homelab deployment]] — from a commit to the cluster: branches, releases, Argo CD, the gitops chart.
4. [[Homelab secrets]] — OpenBao, External Secrets, what is generated and what you give.
5. [[Homelab gateway and sign-in]] — tailnet addresses, the portal, Keycloak.
6. [[Homelab data]] — PostgreSQL, Kafka, backups.
7. [[Homelab observability]] — metrics, logs, traces, probes, alerts.
8. [[Homelab LLM and agent]] — local models, the agents and their tools.
9. [[Homelab security model]] — every layer and what it stops.
10. [[Homelab failure modes]] — what breaks and how it looks.
11. [[Homelab change cookbook]] — to change X, edit Y.

Then [[Homelab decisions]], and the path [[Path - Tour of the homelab]].

## Drawings
- [[Homelab - Components, data and delivery.excalidraw]] — every component, the data it owns and uses, and how a change reaches it
- [[Homelab - Servers, cluster and placement.excalidraw]]
- [[Homelab - From a commit to the cluster.excalidraw]]
- [[Homelab - Secrets from OpenBao to a pod.excalidraw]]
- [[Homelab - How an Ingress becomes a tailnet address.excalidraw]]
- [[Homelab - Restore PostgreSQL from a backup.excalidraw]]
- [[Homelab - Create an account in one step.excalidraw]]
- [[Homelab - Alerts that fire while everything works.excalidraw]]
- [[Homelab - secret-set after the sign-in expires.excalidraw]]
- [[Homelab - Portal start, launcher, issues and logs.excalidraw]]
- [[Homelab - Argo CD sign-in and PKCE.excalidraw]]
- [[Homelab - Grafana MCP refuses the toolbox.excalidraw]]
- [[Homelab - Toolbox crash on Grafana tool parameters.excalidraw]]
- [[Homelab - Deploy notifications, versions and restart.excalidraw]]
- [[Homelab - Platform UIs on the portal.excalidraw]]
- [[Homelab - What happens when you use the portal.excalidraw]]: sign in, ask the assistant, run a workflow, Kitchen, an issue, a platform UI, with what goes in and out at each stage (from before 4.0: the assistant is now the chat, issues are GitHub issues)
- [[Homelab - Portal split and Open WebUI.excalidraw]] — Open WebUI and chat-bridge, the three apps of homelab-ui, Platform cards with issues, the Map from the registry
- [[Homelab - Chat and LLM gateway.excalidraw]] — Open WebUI, chat-bridge, the agents and agent-llm: who calls whom, with which key, and where LiteLLM runs
- [[Homelab - Chat controls and answered by.excalidraw]] — the Auto-approve toggle and the Answered by status, from Open WebUI's filters to the gateway's header and back
- [[Homelab - Service map.excalidraw]] — every service, collector, database and outside service, in the lanes of the portal's Map

## Knowledge it uses
- **Servers:** [[Ansible]], [[systemd]], [[Firewall and nftables]], [[AppArmor]], [[Object storage and Garage]]
- **Kubernetes:** [[Kubernetes]], [[k3s]], [[Pod]], [[Deployment and StatefulSet]], [[Service]], [[ConfigMap and Secret]], [[Volumes]], [[Probes]], [[Jobs and CronJobs]], [[NetworkPolicy]], [[RBAC]], [[Pod security context]], [[Operator]], [[CoreDNS]]
- **Delivery:** [[GitOps and Argo CD]], [[Helm]], [[Container image]], [[Semantic versioning]], [[Git flow]], [[CI with GitHub Actions]], [[YAML and templating]]
- **Networking:** [[Tailscale]], [[Tailscale Kubernetes operator]], [[DNS]], [[TLS and certificates]]
- **Security:** [[OpenBao and External Secrets]], [[Secrets management]], [[OAuth 2.0 and OpenID Connect]], [[Least privilege and defence in depth]]
- **Data:** [[PostgreSQL roles and privileges]], [[Database migrations]], [[Kafka]], [[Backups and restores]]
- **Observability:** [[Observability]], [[Prometheus and PromQL]], [[Loki and LogQL]], [[Distributed tracing and Tempo]], [[OpenTelemetry]], [[Grafana Alloy]], [[Grafana]]
- **AI:** [[Running LLMs locally]], [[llama-swap]], [[OpenAI-compatible API]], [[Model Context Protocol]]

## Where it stands (2026-12-26)
- **Running:** homelab-infra v2.15.0 on both servers, k3s v1.37.4. Argo CD follows the newest tag. Every address answers over HTTPS. PostgreSQL, OpenBao and etcd back up to Garage.
- **Apps:** agent-llm 1.1.0, agent-runtime 4.2.0 (seven agents), agent-toolbox 2.0.3, chat-bridge 2.3.0, homelab-ui 4.1.0, portal-service 2.0.0, kitchen-atelier 1.0.2, tasker-service 3.0.2, notification-service 1.0.2.
- **The LLM gateway is its own project:** [[Agent LLM]] serves every model to the agents and to Open WebUI, each with its own key; the chat has a Thinking menu next to Model; the homelab's old `llm-gateway` chart is gone ([[2026-12-25 agent-llm, the LLM gateway]]). The chat shows which model answered and can auto-approve a plan; each component draws itself on the portal's Map from its registry entry ([[2026-12-26 Chat controls, answered by and the full Map]]).
- **Secrets:** the ones only you can give (`alerting`, `apps/notification-service`, `llm-gateway` with the providers' keys, `mcp/grafana`) are stored.
- **Next:** rehearse [[Homelab - Back up and restore#3. Restore PostgreSQL]] once; let only the toolbox call the Grafana MCP server.

## Guides
[[Homelab guides]] — one guide per job. Start with [[Homelab - Build the homelab from zero]], [[Homelab - Release an app]] and [[Homelab - Check the homelab]].
