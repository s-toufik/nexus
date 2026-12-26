---
type: decisions
project: "[[Homelab]]"
tags: [homelab, decisions]
updated: 2026-12-26
---

# Homelab decisions

Why the homelab is built this way, and what was turned down. Newest first. Read one, then ask yourself whether you'd choose the same today.


## 2026-12-26 — Every component draws itself on the Map
- **Context:** the Map showed the apps and five hand-written boxes; the collectors, the stores, the databases, OpenBao, Argo CD, the consoles, the jobs and the services outside were missing, and one hand-written label lost its words to a comma.
- **Decision:** each component declares its boxes and arrows in a `map:` entry beside its namespace and wave; an app may add boxes or arrows in its own `map:`; `map:` at the top holds the group nodes of the databases and topics, the nodes every app links to (identity, secrets, telemetry, consoles) and the services outside. The helper adds a box per database and per topic, a kind on every arrow (call, data, sign-in, telemetry, secret, delivery, runs) and the namespaces, and fails the render on an arrow to no node, an unknown kind or a duplicate name. The databases list of the components moves from the `postgres` chart into the registry, so the chart and the map read one list.
- **Why:** the registry already says what runs where; a component that says what it talks to beside that can't drift from it, and a typo breaks `make check` rather than the page.
- **Alternatives:** one hand-written `serviceMap` for everything (it was what went stale); reading the cluster at run time (the portal would need cluster rights, and would show what runs, not what is meant to).
- **Consequences:** a new component needs a `map:` entry to appear; `homelab-ui` 4.1.0 had to be live before 2.15.0, since 4.0.0 refuses the new kinds.

## 2026-12-26 — The menu sync installs the chat filters, with a key limited to two routes
- **Context:** the Auto-approve toggle and the Answered by status are Open WebUI filters, attached to every agent. The sync's API key reached only `/api/v1/models`, so 2.14.0's first sync was refused (403) and stopped before the menus.
- **Decision:** the key also reaches `/api/v1/functions`; the job saves the agents' menus first, then installs, updates and switches on the filters.
- **Why:** the filters live in Git with the menus, and one job keeps both; saving the menus first means a filter that fails never stops what the chat needs to work.
- **Consequences:** the key can write Open WebUI functions, which run code inside Open WebUI. It is read from OpenBao and the `chat` namespace, where the `open-webui` Secret's session key already gives more.

## 2026-12-25 — The LLM gateway is an app, its keys a component
- **Context:** the gateway was a local chart, `llm-gateway`, holding LiteLLM's configuration in Helm values. Thinking per provider and one key per client needed code and tests.
- **Decision:** the gateway is the app `agent-llm` ([[Agent LLM]]), with a database and the console `llm-gateway`; its keys are the component `agent-llm-keys`, which generates the master key, the admin UI's password and one key per client in OpenBao (`prefix: sk-` on a generated entry), and gathers them with the providers' keys at `llm-gateway`. Open WebUI reads `open-webui/llm-client`, the agents `apps/llm-client`. The cut-over took three releases (2.11 next to the old one, 2.12 clients moved, 2.13 old one removed).
- **Why:** the homelab keeps platform plumbing; behavior with tests lives in a project. Generated keys keep the rule that only outside credentials come from you.
- **Consequences:** the root chart refuses a component and an app with the same name, since both become an Argo CD Application of that name: the first name of the keys component, `agent-llm`, made the app replace its own keys.

## 2026-12-24 — The chat is a platform component, the bridge an app
- **Context:** Open WebUI replaces the portal's Assistant. It is a third-party chart with its own sign-in, database and volume; chat-bridge is an app of ours that the agents must accept.
- **Decision:** Open WebUI is a component in its own namespace `chat` (Pod Security `restricted`, its Ingress and secrets in the local chart `chat`), a platform client `open-webui` in the realm with the client scope `homelab-api`, and a database `open_webui` with the extension `vector` in the `postgres` chart. chat-bridge is an ordinary app in the registry, whose NetworkPolicy admits only `chat` and `monitoring`.
- **Why:** a third-party UI that stores people's conversations gets the same treatment as the other platform UIs — its own namespace, its own client, no shared secret — while the bridge, which holds no credential and passes on the person's token, needs nothing an app doesn't already have. The `homelab-api` scope is what lets the agents accept Open WebUI's tokens without any change to them.
- **Alternatives:** Open WebUI in `apps` (an app chart it isn't, and a wider NetworkPolicy); a service account for the bridge (every agent would answer one identity, and the roles of the person would be lost).
- **Consequences:** databases may list extensions and platform clients may add client scopes; a client with `homelab-api` can call every app as its user, so the scope is given to a client only for a reason like this one.

## 2026-12-24 — The map and the issue links come from the registry
- **Context:** the portal's new Map needs every service and call, and each Platform card a link to its repository's issues.
- **Decision:** `homelab.map` renders `PORTAL_MAP` from the apps registry (`kind`, `description`, `calls`, client roles, databases, Kafka) and `serviceMap`; `homelab.github` derives `https://github.com/<owner>` from `site.repository`, and each card's `issues` is built with it. The `app:issues` role is gone, and `extraRoles` stays for the next app that checks a role of its own.
- **Why:** the registry is already the source of truth for routes, roles, NetworkPolicies and databases; the map drawn from it can't go stale. The owner comes from the site, so no account name is written in the values.
- **Consequences:** an app's entry gains `description`, `kind` and `calls`; the app chart never sees them.

## 2026-12-20 — Every platform UI signs in with Keycloak, by itself or behind oauth2-proxy
- **Context:** the portal's Platform page should open every infrastructure tool, but Prometheus, Alertmanager, Alloy and llama-swap have no sign-in at all, and Kafka UI and Headlamp were not deployed.
- **Decision:** a UI that speaks OpenID Connect signs in with its own Keycloak client: Kafka UI and Headlamp as public clients with PKCE, beside Argo CD, Grafana and OpenBao. The others sit behind the local chart `consoles`: one oauth2-proxy per UI, read from a `consoles:` registry, sharing one confidential client `consoles` with PKCE, admitting only `homelab-admins`. Prometheus's and Alertmanager's external URLs point at their consoles.
- **Why:** one place to sign in, one group that decides, and no tool open on the tailnet without a sign-in. A registry makes the next console one entry; the Keycloak client gains its redirect from the same list.
- **Alternatives:** Tailscale identity headers alone (no group check, and every member gets in); one Keycloak client per console (more secrets for the same rule); oauth2-proxy in front of every UI, Grafana and Argo CD included (they would lose their own roles); a UI for Loki, Tempo, Garage, CloudNativePG, Strimzi, cert-manager and Reloader (Grafana reads the first two; the others have none worth exposing).
- **Consequences:** a console session is refreshed with Keycloak every 5 minutes, so a sign-out ends it soon. Inside the cluster the consoles' Services still answer without a sign-in; the tailnet address is what is guarded.

## 2026-12-20 — Headlamp acts as you on the Kubernetes API
- **Context:** Headlamp needs rights on the Kubernetes API. Its chart binds `cluster-admin` to its own service account by default.
- **Decision:** that binding is off. The k3s API server trusts Keycloak ID tokens for the audience `headlamp` (structured authentication configuration, written by Ansible), maps `preferred_username` and `groups` under the prefix `oidc:`, and the Keycloak chart binds `oidc:homelab-admins` to `cluster-admin`.
- **Why:** the API checks the rights of the person, and its audit log names them. Removing someone from `homelab-admins` removes their cluster rights at their next token.
- **Alternatives:** Headlamp's service account as `cluster-admin` (anyone who gets into Headlamp is admin, and the audit log shows only Headlamp); the Tailscale API proxy for Headlamp (it serves tailnet identities, not Keycloak's groups).
- **Consequences:** the control plane needs `make servers` once, and the API server reaches Keycloak through the tailnet at start. Until then, Headlamp signs in but lists nothing.

## 2026-12-20 — Argo CD tells Slack what it deployed
- **Context:** a release or a deployment pull request merged, but nothing said when the new version actually ran; you had to watch Argo CD.
- **Decision:** Argo CD Notifications posts to the `alerting` Slack webhook once a new revision is synced and healthy: one message per app (label `homelab/kind=app`) and one per homelab-infra release (label `homelab/kind=root`), once per revision. `make show-versions` lists what runs.
- **Why:** the message comes from the one component that knows a version runs and is healthy, not from the workflow that merely asked for it.
- **Alternatives:** a message from the promote workflow (sent before the deployment happens or fails); one message per component (every release would speak twenty times, since their revision is the homelab-infra commit).
- **Consequences:** the root application's label is set by Ansible (`make bootstrap`, `make pin`, `make unpin`).

## 2026-12-20 — A release tag deploys itself
- **Context:** after an app's release, you still had to run `make deploy` by hand.
- **Decision:** the shared release workflow ends with a job that starts homelab-infra's promote workflow, with a short-lived GitHub App token. `make deploy` stays for snapshots and rollbacks.
- **Why:** a tag on main already means "this version goes out"; the deployment pull request still passes CI and leaves a record.
- **Alternatives:** Argo CD Image Updater (writes to git from the cluster, and bypasses the release's checks); Renovate on the app charts (a delay, and a pull request to merge by hand).
- **Consequences:** each app repository holds the GitHub App's two secrets, and the App needs `Actions` write on homelab-infra.

## 2026-12-19 — Argo CD signs in from the browser, with PKCE
- **Context:** the realm requires PKCE from every platform client. Argo CD's server-side sign-in never sends a code challenge, so Keycloak refused every Argo CD sign-in since 2.0.0.
- **Decision:** the `argocd` client is public (`public: true` in `platformClients`, no secret, `webOrigins +`, redirect `/pkce/verify`) and Argo CD sets `enablePKCEAuthentication: true`, its browser PKCE flow.
- **Why:** PKCE stays required for every client, and Argo CD's Keycloak guide calls a PKCE client the way to also sign in from the `argocd` CLI.
- **Alternatives:** drop the PKCE requirement for `argocd` only (the one platform client without it, and the CLI would still fail).
- **Consequences:** `kv/oidc/argocd` and the Secret `argocd-oidc` are no longer used; the token exchange happens in the browser.

## 2026-12-19 — An app declares the roles it checks itself
- **Context:** portal-service requires `app:issues` for every issue call, but the realm gets one role per app `role:`, and portal-service's is `app:portal`. The role didn't exist: nobody could report or list an issue, admins included.
- **Decision:** an app may list `extraRoles:` beside `role:`; the realm creates both. portal-service lists `extraRoles: [app:issues]`, and `homelab-users` get it in `userRoles`.
- **Why:** `role` already means the role a caller needs to reach the app at all: the app chart passes it as `APP_REQUIRED_ROLE`. Roles an app checks on some routes are another thing and get their own field.
- **Alternatives:** turning `role` into a list (breaks `APP_REQUIRED_ROLE` in app chart 1.0.1); a realm-wide list of extra roles in the keycloak values (the role would live far from the app that checks it).
- **Consequences:** a new role reaches a person at their next sign-in.

## 2026-12-19 — The overcommit alerts are off
- **Context:** kube-prometheus-stack's `KubeMemoryOvercommit` fired as soon as the alerts reached Slack: the pods request more memory than the control plane could hold if the worker were lost.
- **Decision:** `KubeCPUOvercommit` and `KubeMemoryOvercommit` are turned off with `defaultRules.disabled`.
- **Why:** The rules check that the cluster survives losing its biggest node. Here the control plane is tainted and one worker runs every app, so losing the worker always stops the apps; the rules would fire forever and teach you to ignore alerts. A worker's own failure is already visible: its node, the apps' `ApplicationUnhealthy` and the probes.
- **Alternatives:** keeping them and silencing them in Alertmanager (a permanent silence hides the reason); a second worker (the rule would mean something, at the cost of a server); a homelab rule on the worker's own requests (no second use yet: a pod that doesn't fit stays Pending and its app turns Degraded).
- **Consequences:** A second worker should turn them back on.

## 2026-12-18 — PostgreSQL restores in place, into a new folder
- **Context:** Backups ran every day, but nothing declared how to restore one: a restore meant writing a recovery `Cluster` by hand under pressure.
- **Decision:** The `postgres` chart has a `restore` switch. With `restore.enabled`, it renders `bootstrap.recovery` from the folder `restore.serverName`, at `restore.backupID` (that backup exactly) or `restore.targetTime` (that moment), or everything archived. The Cluster keeps its name; it is deleted while Argo CD is paused for it, and Argo CD recreates it from the bucket. The restored cluster writes to a new folder, `backup.serverName`.
- **Why:** The restore lives in git and is reviewed like any change. The apps keep their host, Secret and password: the new Cluster sets each role's password from OpenBao. CloudNativePG refuses to archive into a folder that holds another cluster's WAL, so a new folder is the supported way, and the chart refuses to render the same name twice.
- **Alternatives:** a new Cluster name per restore (no manual delete, but every app's host changes, and Argo CD would prune the old cluster before the restore is proven); skipping CloudNativePG's empty-archive check to keep one folder (mixes two clusters' WAL and turns off a safety check); a restore script outside git (nothing to review, and drifts from the chart).
- **Consequences:** Deleting the Cluster is a manual, deliberate step. The old folder is no longer pruned and is deleted by hand after 30 days. A restore brings every database back to the same moment, Keycloak's included.

## 2026-12-18 — The app chart requires the platform's names
- **Context:** App chart 1.0.0 defaulted `global.cluster` to `workloads`, a cluster that no longer exists. homelab-infra already passed `homelab`, so the default never reached the cluster, but it kept the old design alive in the chart and would label telemetry wrongly for any render without the value.
- **Decision:** App chart 1.0.1 has no default for `global.cluster`: it is required, like `global.site.tailnet`. homelab-infra passes both; the release workflow renders each app's chart with test values. Every app was re-released on 1.0.1.
- **Why:** One source of truth for the platform's names, homelab-infra's apps template. A missing name fails the render instead of shipping a wrong label.
- **Alternatives:** defaulting to `homelab` (the name in two places again, which is how `workloads` outlived its cluster); writing `deployment.environment.name=homelab` in the chart and dropping the value (the chart would decide the platform's name).
- **Consequences:** A new required platform value needs a test value in `ci-workflows/release.yml`, released before the chart that requires it.

## 2026-12-18 — k3s v1.37.4 for the AppArmor fix
- **Context:** On Ubuntu 26.04, `kernel.apparmor_restrict_unprivileged_unconfined=1` turns runc's profile change into a stack, `cri-containerd.apparmor.d//&unconfined`. containerd's default profile allowed signals only to its exact label, so processes in one container couldn't signal each other. PostgreSQL could not stop its own server and crash-looped.
- **Decision:** Run k3s v1.37.4, whose containerd 2.3.8 allows signals and ptrace to the stacked label. Reboot each node after the upgrade.
- **Why:** It fixes the cause, where the responsibility is: the runtime's profile. containerd keeps a profile that is already loaded, so the reboot makes the kernel load the new one.
- **Alternatives:** turning the restriction off with the sysctl (weakens a host protection for every process); running PostgreSQL `unconfined` (removes AppArmor from the container that holds the data); loading our own copy of the profile (a patch to maintain against every containerd release).
- **Consequences:** k3s upgrades are a guide of their own, with a reboot. [[AppArmor]] explains the mechanism.

## 2026-12-18 — Ingresses advertise in HTTP redirect mode
- **Context:** Every Tailscale Service but Argo CD stayed at "0 hosts". In HTTPS-only mode, the proxy advertises a Service only once it holds a certificate. The certificate needs the name approved, and auto-approval happens only on advertise: a loop with no way out.
- **Decision:** Every Ingress carries `tailscale.com/http-redirect: "true"` through the shared `lib.ingress` template. The proxy advertises at once, the policy approves by tag, and the certificate follows. Port 80 only redirects.
- **Why:** No human step, and the same for every Ingress.
- **Alternatives:** approving each Service by hand (a manual step on every rebuild); one proxy per Ingress without proxy groups (more devices, more pods).
- **Consequences:** Port 80 is open to members, and only redirects. The policy grants 443 and 80 to `tag:k8s-ingress`.

## 2026-12-18 — One cluster on two servers
- **Context:** The first rebuild had two clusters, hub and workloads, linked by Tailscale proxies: an API proxy, egress proxies and a telemetry intake. It needed per-cluster values, cross-cluster secrets and three kinds of proxy, and it was hard to understand.
- **Decision:** One k3s cluster: the control plane is the k3s server, tainted, and runs delivery, secrets and observation. The worker joins as an agent and runs everything else. Placement is a toleration and a node selector.
- **Why:** Same separation of duties, without anything to link: one Argo CD, one secret store, one API, one values file per component.
- **Alternatives:** two clusters (kept the separation but doubled the moving parts); a single node (no separation: the observer dies with the observed).
- **Consequences:** The control plane is a single point of failure for the API, CoreDNS and delivery. The worker can fail without losing observation.

## 2026-12-18 — Pods reach the tailnet through their node
- **Context:** Grafana, Argo CD and OpenBao must reach `keycloak.<tailnet>` for sign-in, and the probes must call every address.
- **Decision:** CoreDNS forwards the tailnet zone to Tailscale's resolver, and the node's `tailscaled` carries the traffic as `tag:server`. The policy allows `tag:server` → `tag:k8s-ingress:443` and nothing else outside the cluster ports.
- **Why:** No egress proxies or sidecars, and one rule in the policy.
- **Alternatives:** egress proxy groups (more devices and Services to maintain); Tailscale sidecars in each pod (privileged containers everywhere).
- **Consequences:** Every pod on a node shares the node's tailnet identity, so the policy must stay narrow.

## 2026-12-17 — OpenBao is the only home of secrets
- **Context:** Secrets used to come from values files on the Mac and live only in Kubernetes Secrets: no audit, no rotation, no backup.
- **Decision:** OpenBao on the control plane, with Raft storage, a static seal, a daily snapshot and an audit log. External Secrets copies paths into Kubernetes Secrets. The cluster generates every password it can and pushes it once; you give only outside credentials.
- **Why:** One source of truth with policies, an audit trail and a backup; nothing secret in git or on the Mac.
- **Alternatives:** SOPS or Sealed Secrets in git (encrypted, but no audit or rotation, and a key to protect anyway); HashiCorp Vault (same model, not open source); plain Secrets (no source of truth).
- **Consequences:** OpenBao must be up for new Secrets, and its configuration is applied by `make openbao` because it must run first.

## 2026-12-17 — Argo CD follows the newest tag; a deployment is a one-file pull request
- **Context:** Deployments ran `helmfile` from the Mac: nothing recorded what ran, and nothing healed drift.
- **Decision:** The root Application follows `targetRevision: "*"`. Every merge to main is tagged. `make deploy` opens a pull request that changes only `gitops/releases/<chart>.yaml` and merges itself.
- **Why:** Every running state is a named version in git, drift heals itself, and two deployments never conflict.
- **Alternatives:** Argo CD on the main branch (a moving target); Argo CD Image Updater (writes back to git outside review); one shared versions file (every deployment conflicted with the next).
- **Consequences:** A deployment makes a homelab-infra patch release. `make pin` exists to try a branch.

## 2026-12-17 — Ansible configures the servers
- **Context:** The old server was set up by following a long guide by hand.
- **Decision:** Roles `base`, `firewall`, `power`, `tailscale`, `garage` and `k3s`, run from the Mac over Tailscale SSH; `make servers`.
- **Why:** Repeatable, reviewable, and a new or rebuilt server is one command.
- **Alternatives:** the guide by hand (drifts, forgets steps); cloud-init only (runs once, can't converge later).
- **Consequences:** Every server change goes through a role.

## 2026-12-17 — Tailnet-only exposure through the Tailscale operator
- **Context:** A gateway (Caddy with oauth2-proxy) published every tool on one domain, with a forward-auth check in front.
- **Decision:** Each Ingress becomes a Tailscale Service with its own certificate. Keycloak signs people in, and each app checks the token's audience and role itself.
- **Why:** No public surface, no gateway to maintain, and authorisation sits next to the code it protects.
- **Alternatives:** Caddy and oauth2-proxy (a gateway and a session layer to maintain); a public tunnel (an internet surface).
- **Consequences:** Only tailnet members can reach anything, so an account needs a tailnet device and a Keycloak account.

## 2026-12-17 — PostgreSQL only
- **Context:** MongoDB held the agents' conversations, PostgREST served Tasker, and both needed their own operations.
- **Decision:** PostgreSQL for every service, one database and role per consumer. MongoDB and PostgREST are gone.
- **Why:** One database engine to back up, monitor and secure.
- **Alternatives:** keeping MongoDB for documents (JSONB covers the need).
- **Consequences:** The agents store their history in PostgreSQL.

## 2026-12-17 — Garage on the hosts holds the backups
- **Context:** Backups must outlive the cluster, and etcd snapshots need S3 before the cluster exists.
- **Decision:** Garage runs as a systemd service on every server, replication factor 2, one bucket and key per consumer, reached on a node-local address.
- **Why:** Every backup exists on both disks and survives a lost cluster.
- **Alternatives:** MinIO in the cluster (dies with it); a cloud bucket (cost, and data leaves home).
- **Consequences:** Off-site copies are not covered yet.

## 2026-12-17 — Keep main and develop
- **Context:** Changes need a place to stack up and be tried before a release.
- **Decision:** `feature/` and `fix/` branches go into develop; develop goes to main. A `vX.Y.Z-snapshot.N` tag on develop is a snapshot; `vX.Y.Z` on main is a release, deployed automatically.
- **Why:** Releases stay deliberate, and snapshots can still be deployed on purpose.
- **Alternatives:** trunk-based development (turned down: don't propose it again).
- **Consequences:** CI rejects a release tag on develop and a snapshot tag on main.

## 2026-12-17 — Rebuild from scratch
- **Context:** The single-server homelab had grown by patches: helmfile, a gateway, two databases, hand-run setup.
- **Decision:** A greenfield rebuild on two servers, with empty data and no migration of the old one.
- **Why:** A design chosen as a whole, not inherited piece by piece.
- **Alternatives:** migrating the old setup step by step (keeps its shape and its patches).
- **Consequences:** Old accounts, secrets and data were not carried over.
