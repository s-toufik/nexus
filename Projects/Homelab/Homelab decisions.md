---
type: decisions
project: "[[Homelab]]"
tags: [homelab, decisions]
updated: 2026-12-11
---

# Homelab decisions

Why the homelab is built this way, and what was turned down. Newest first. Read one, then ask yourself whether you'd choose the same today.

## 2026-12-08 — Tasker leaves PostgREST for services of its own
- **Updated (2026-12-11):** one tasker-service instead of tasker-api and tasker-executor; notifications on Slack and email.
- **Context:** Tasker stored workflows through PostgREST with row-level security and ran graphs in the browser. Server-side runs, schedules, an agent block and notifications need code that runs somewhere: a schema can store rows, not run a scheduler or talk to Kafka.
- **Decision:** [[Tasker]] (tasker-service) and [[Notification service]] join the `apps` group. Migration `013` drops Tasker's RLS policies, its gateway functions and `tasker_web`; `014` converts the saved blocks to cards and adds schedules, runs, run steps and the outbox under a `tasker_service` login role; `015` creates the `notification` schema for `notification_service`. Caddy sends `/api/tasker` to tasker-service (admin paths `admin_only`) and `/api/notifications` to notification-service, each with its own gateway secret. The Tasker PostgREST release is uninstalled; `postgrest-issues` stays.
- **Why:** the access rule (owner or admin) is easier to express and test in a service than in policies, and the services need the rows anyway. PostgREST keeps doing what it does well: plain CRUD for the issue reports.
- **Alternatives:** keep PostgREST for storage and add a separate runner (two ways into the same tables, two places for the access rule); an API and a separate executor joined by Kafka, first built and then folded into one service before any deploy ([[Tasker decisions]]).
- **Consequences:** `mcp` (the agent's SQL tools) can read Tasker's tables now that RLS is gone, so the full `postgres_*` set stays limited to the `analysis` scope (kitchen only gets aliases fixed to its own tables). The move needs a once-only sequence on the server (DevOps guide, "Move Tasker from PostgREST to tasker-service (once)"). Workflows keep their rows; their JavaScript code blocks must be rewritten in Python.

## 2026-12-05 — Alloy is the one collector
- **Context:** three collectors ran side by side: the OTel Collector (the apps' OTLP), kafka-exporter (Kafka's metrics) and Alloy (the server, containers, pod logs). Three images to upgrade, three configs, two more Prometheus targets, and Prometheus scraped the LLM twice (a static target and llm-sd's).
- **Decision:** Alloy receives the apps' OTLP (`otelcol.receiver.otlp` on `10.250.0.1:4317/4318` and the Tailscale address) and runs Kafka's exporter (`prometheus.exporter.kafka`, pushed as `job="kafka"`). The OTel Collector and kafka-exporter releases are gone. Apps set `OTEL_HOST: alloy`; behind a NetworkPolicy they reach it through `ipBlock 10.250.0.1/32`, because Alloy is on the host network. Each source is collected once, by Alloy or by Prometheus. Every store is on a persistent volume and deletes its own old data: Prometheus 30 days / 50 GB, Loki's compactor 30 days, Tempo 7 days; `make verify` checks each.
- **Why:** Alloy contains the OTel Collector's components and the exporters, so one process does the job of three, with one config and one UI that shows the whole pipeline.
- **Alternatives:** keep the OTel Collector for OTLP (a known, plain component, but two collectors to understand); the Kafka exporter as a sidecar of Kafka (still a separate image and target).
- **Consequences:** Alloy needs Prometheus, Loki, Tempo and Kafka to start, and after a reboot restarts until Kafka answers. `:9308` is gone from the gateway. Alloy's memory limit went up to 1 GiB, and its `memory_limiter` drops OTLP data at 80% rather than letting it be killed. The chart copies `podAnnotations` to Jobs and CronJobs, so their logs aren't stored twice.

## 2026-12-05 — Scheduled jobs stay CronJobs
- **Context:** kitchen-atelier's `refresh-ingredients` and `refresh-products` run as Kubernetes CronJobs. Celery with Kafka was considered.
- **Decision:** keep CronJobs. `kubectl -n homelab create job --from=cronjob/<name> <name>-now` runs one on demand.
- **Why:** the schedule is the cluster's, a run is a pod with its own logs and exit code, and nothing runs between runs. Celery needs a broker, a beat scheduler and workers that are always on; Kafka isn't a scheduler, and isn't a good Celery broker.
- **Alternatives:** Celery (with Redis or RabbitMQ); arq or Dramatiq for jobs triggered by a user or an event, if that need comes.
- **Consequences:** no new service. A job that must react to an event, not a clock, would be the moment to look again.

## 2026-11-19 — A PostgREST role's membership belongs in the chart, not a migration
- **Context:** the Issues feature's `GET /api/issues/reports` failed every request with Postgres `42501` ("permission denied to set role \"issues_web\""), surfaced through PostgREST as a `401` and by homelab-ui as a generic "you don't have access" message. A migration (`007_create_issues_schema.sql`) granted `issues_web` to `postgrest` on creation; re-running an equivalent `GRANT` in a later migration (`010`) didn't fix it either — `pg_has_role('postgrest', 'issues_web', 'member')` kept coming back `false`.
- **Decision:** `postgrest` is a CloudNativePG-managed role (`repository/postgres/values.yaml.gotmpl`, so CNPG can inject its password from a Secret), declared with `inRoles: [tasker_web]` — and CloudNativePG's managed-roles reconciler treats that list as the role's *complete* desired membership, revoking anything granted outside it on every reconcile. A migration's `GRANT issues_web TO postgrest` took effect for one reconcile cycle and was then silently reverted, over and over. The fix is declarative, not another grant: add `issues_web` (`login: false`, mirroring `tasker_web`) to the chart's `roles:` list and to `postgrest`'s `inRoles`, so CloudNativePG itself keeps granting it instead of fighting it.
- **Why:** whichever system is declarative and reconciling wins against whichever is imperative and one-shot. The migration's grant was correct SQL that simply couldn't survive contact with a controller converging to a different declared state every few minutes.
- **Consequences:** homelab-infra's `Q&A.md` — "How do I add another PostgREST role like tasker_web?" — now spells out both required edits (the migration *and* `postgrest`'s `inRoles`) so the next schema added behind PostgREST doesn't lose a day to the same silent revert. `make apply R=postgres` applies it.

## 2026-11-15 — The gateway checks the page, not only the sign-in
- **Decision:** every `/api/<tool>/` route also asks oauth2-proxy for the page's role (`(page_access)`, `allowed_groups=role:admin,role:<page>`), and `/api/people/` reaches Keycloak's admin API with the admin's own token; the `admin` role carries realm-management's `view-users`, `query-users`, `manage-users`. Page roles are listed once in `gateway/keycloak/pages.txt`.
- **Why:** homelab-ui now hides pages per person ([[Homelab UI decisions]]); hiding must never be the only lock.
- **Consequences:** a role given or taken counts at the next session refresh (at most 4 minutes); `make user-grant` / `make user-revoke` do it from the terminal.

## 2026-11-15 — One release per agent
- **Context:** agent-runtime became one runtime for many agents ([[Agent runtime agents]]).
- **Decision:** a release `agent-<name>` per agent, generated in `helmfile.yaml.gotmpl` from `agents:` in `environments/default.yaml`, each with its own `apps/agent-<name>/values.yaml.gotmpl` (`AGENT`, its MongoDB database `agent_<name>`, its tasks table `tasks_<name>`). The entry agent (the orchestrator, the supervisor since it replaced orchestrator and chat) keeps `:8000` and `/api/agent`, and gets every agent's URL; the gateway adds `/api/agents/<name>/`; the toolbox admits pods labelled `homelab.io/role: agent`. The old `agent-runtime` release is `installed: false`.
- **Why:** separate state, tools, restarts and logs per agent, and the same image for all.
- **Alternatives:** one release with several containers (one restart takes all); one values file templated from the release's labels (fewer files, but helmfile can't be rendered on the Mac to check it).
- **Consequences:** eight pods at 256–512 MiB each; adding an agent touches `agents:`, its values folder, the supervisor's values and the gateway pattern ([[Homelab - Run the LLM and agent]]).

## 2026-11-08 — MCP servers' write access is a deployment switch
- **Context:** the agent can use Grafana, MongoDB and PostgreSQL through their MCP servers. Writing is useful sometimes, dangerous always.
- **Decision:** one switch per server, `mcp.<server>.write` (default `false`), that sets both the server's mode flag and its database account's rights.
- **Why:** two independent locks; a bug in one doesn't open the other. Changing it needs a commit, so it's deliberate and visible in history.
- **Alternatives:** read-only forever (too limiting); write always on (one prompt injection away from damage); a runtime toggle in the UI (invisible, easy to forget on).
- **Consequences:** turning write on is a deploy and a toolbox restart.

## 2026-11-07 — Headlamp for admins, through kube-api
- **Context:** a full Kubernetes dashboard was wanted; Kubernetes Dashboard was retired in January 2026.
- **Decision:** Headlamp on `:4466`, admins only, pointed at `kube-api` (a `kubectl proxy` with cluster-admin) — no token of its own.
- **Why:** one place holds the admin credentials, fenced by NetworkPolicy and the `admin` role at Caddy.
- **Alternatives:** Headlamp with its own service-account token (a second copy of admin power); only homelab-ui's own Kubernetes page (less complete).

## 2026-11-07 — Rebuild every tool UI natively in homelab-ui
- **Context:** Grafana, Kafka UI etc. each have their own look; iframes can't share the theme or the assistant panel.
- **Decision:** homelab-ui calls the tools' APIs through Caddy's `/api/<tool>/*` routes (path-allow-listed) and draws its own pages; the original UIs stay on their ports.
- **Why:** one coherent control center with the agent beside every page.
- **Consequences:** Caddy grew one allow-listed route per tool API; writes need `X-Homelab-Request` and sometimes `admin`.

## 2026-11-06 — One folder per release, grouped
- **Decision:** `<group>/<release>/values.yaml.gotmpl` with the config files it reads beside it; groups `platform`, `repository`, `message-broker`, `observability`, `gateway`, `llm`, `apps` — also helmfile labels (`make apply G=…`).
- **Why:** one rule to find any file; groups map to how you think about the system.
- **Alternatives:** a flat list (hard to navigate at 30 releases), an `ai` group (rejected: `apps` is only *your* apps).

## 2026-11-03 — MongoDB pinned to 7.0
- **Context:** MongoDB 8 refuses to start on Linux 6.19–7.0.13; the server runs 7.0.0.
- **Decision:** 7.0.x until the kernel or MongoDB changes.
- **Lesson:** upgrades have platform requirements; read release notes.

## 2026-10-30 — Greenfield on Kubernetes, no Docker Compose
- **Context:** the homelab ran on Docker Compose.
- **Decision:** stop Compose, rebuild on k3s with Helm and helmfile, no coexistence, no data migration; Docker removed from the server.
- **Why:** declarative desired state, self-healing, probes, NetworkPolicies, RBAC, operators (CloudNativePG), and the same skills as in companies.
- **Alternatives:** keep Compose (simpler, but no policies, no operators, manual ordering); full Kubernetes with kubeadm (heavy for one node); Nomad (smaller ecosystem).
- **Consequences:** more concepts to learn — that's the point.

## 2026-10-30 — k3s, pinned, without Traefik and ServiceLB
- **Why k3s:** a certified Kubernetes in one binary, low memory, built-in containerd, local-path storage, CoreDNS, metrics-server.
- **Why without Traefik:** Caddy stays the gateway — it handles Tailscale certificates natively and `forward_auth` simply.
- **Why without ServiceLB:** ports are published with `hostPort` on the Tailscale address instead of `LoadBalancer` Services that would bind every address.
- **Alternatives:** minikube / kind (dev tools, not for always-on), MicroK8s (snap-based), kubeadm (more to maintain).

## 2026-10-30 — One generic `app` chart for everything
- **Decision:** kube-charts' `app` chart runs every service; each release only sets what differs.
- **Why:** secure defaults in one place; a fix there fixes all; values files read alike.
- **Alternatives:** upstream charts per service (Bitnami etc.: each with its own conventions, often more than needed; Bitnami's free images also changed terms in 2025); a chart per app (duplication).
- **Exceptions:** CloudNativePG and Reloader (public charts are the right tool).

## 2026-10-30 — App release = git tag; image and chart share the version
- **Decision:** `vX.Y.Z` on an app → image `toufik142/<app>:X.Y.Z` and chart `ghcr.io/s-toufik/charts/<app>:X.Y.Z`; the app's `devops/helm/values.yml` is baked into its chart. The server picks a version in `versions.yaml`.
- **Why:** one number = one release; rollback is one command; the app owns how it runs, the server only adds what's local.
- **Alternatives:** `latest` tags (no rollback, no idea what runs); GitOps controller (Argo CD, Flux) — more moving parts for one server, though it's the natural next step.

## 2026-10-30 — CloudNativePG for PostgreSQL
- **Why:** declarative roles and databases (replaces hand-written provisioning scripts), password reload, TLS, metrics, a path to replicas and backups to object storage.
- **Alternatives:** a plain StatefulSet (you write the operations yourself), Bitnami chart.

## 2026-10-30 — Secrets created on the server, never in git
- **Decision:** `scripts/secrets.sh` with a `SPECS` list generates or prompts for every Secret; k3s encrypts them at rest; Reloader restarts pods on change.
- **Why:** nothing secret in the repository, which is shareable; simple for one server.
- **Alternatives:** SOPS / sealed-secrets (secrets in git, encrypted: good for teams and rebuilds), External Secrets with a vault (heavier).
- **Consequences:** a rebuilt server gets *new* secrets; data restored from backup needs its passwords re-applied.

## 2026-10-30 — Tailnet only, a fixed node IP
- **Decision:** every published port binds to the Tailscale address; Kubernetes uses `10.250.0.1` on a dummy interface; nftables keeps Kubernetes' ports off the LAN.
- **Why:** nothing exposed to the internet or the home network; Ethernet↔Wi-Fi failover doesn't break the cluster.
- **Alternatives:** expose through a reverse tunnel (Cloudflare Tunnel) — more reach, more attack surface.

## Before the move — Caddy + oauth2-proxy + Keycloak for single sign-on
- **Why:** every tool behind one sign-in without each needing OIDC support; accounts with a real password policy; Caddy's `forward_auth` keeps the gateway config readable.
- **Alternatives:** Authelia / Authentik (all-in-one, also good), each tool's own login (N passwords), basic auth (no policy, no logout).
