---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab]
updated: 2026-12-25
---

# Homelab - Build the homelab from zero

> From two prepared servers to a running homelab.

**Where:** your Mac, in homelab-infra · **All guides:** [[Homelab guides]]

## 1. Tools and inventory
1. Install the tools of the repository:
   - `make deps`
   - raw: `uv sync && uv run ansible-galaxy collection install -r ansible/requirements.yml -p ansible/collections`
2. Copy `ansible/inventory/hosts.example.yml` to `hosts.yml` and fill in the site and both servers.

## 2. Servers
1. Configure both servers:
   - `make servers`
   - raw: `cd ansible && uv run ansible-playbook playbooks/servers.yml`
2. Check: `ssh root@<control-plane>.<tailnet> kubectl get nodes` → both nodes `Ready`.

## 3. Hand the cluster to Argo CD
1. Put the operator client in the environment, without echo:
   - `read -rsp "operator client ID: " TS_OAUTH_CLIENT_ID; echo; export TS_OAUTH_CLIENT_ID`
   - `read -rsp "operator client secret: " TS_OAUTH_CLIENT_SECRET; echo; export TS_OAUTH_CLIENT_SECRET`
2. Seed the cluster:
   - `make bootstrap`
   - raw: `cd ansible && uv run ansible-playbook playbooks/bootstrap.yml -e 'cluster_bootstrap_revision=*'`
3. Clear the environment: `unset TS_OAUTH_CLIENT_ID TS_OAUTH_CLIENT_SECRET`
4. When `homelab-api` is online under Services in the Tailscale admin console, add the context:
   - `make kubeconfig`
   - raw: `/Applications/Tailscale.app/Contents/MacOS/Tailscale configure kubeconfig homelab-api && kubectl config rename-context homelab-api.<tailnet> homelab`
5. Check:
   - `make status`
   - raw: `kubectl --context homelab get nodes && kubectl --context homelab -n argocd get applications -o custom-columns='NAME:.metadata.name,SYNC:.status.sync.status,HEALTH:.status.health.status,REVISION:.status.sync.revision'`
   - → the components become `Synced` wave by wave; apps waiting for secrets stay `Degraded`.

## 4. OpenBao
1. Initialise and configure it:
   - `make openbao`
   - raw: `cd ansible && uv run ansible-playbook playbooks/openbao.yml`
2. Move `~/.homelab/openbao-init.json` into your password manager, then `rm ~/.homelab/openbao-init.json`.

## 5. Your account
1. Create it:
   - `make user-add USER=<name> GROUP=homelab-admins`
   - raw: `kubectl --context homelab -n identity exec -it deploy/keycloak -- sh -c 'kc=/opt/keycloak/bin/kcadm.sh; $kc config credentials --server http://localhost:8080 --realm master --user "$KC_BOOTSTRAP_ADMIN_USERNAME" --password "$KC_BOOTSTRAP_ADMIN_PASSWORD" && $kc create users -r homelab -s username=<name> -s enabled=true -s "groups=[\"homelab-admins\"]" -s "requiredActions=[\"UPDATE_PASSWORD\",\"CONFIGURE_TOTP\"]" && $kc set-password -r homelab --username <name> --temporary'`
2. Open `https://homelab.<tailnet>`, sign in, set your password and TOTP.
3. Configure OpenBao's Keycloak sign-in:
   - `make openbao`
   - raw: `cd ansible && uv run ansible-playbook playbooks/openbao.yml`

## 6. The secrets only you have
1. In Grafana, Administration, Service accounts: create `mcp` with the Viewer role and add a token.
2. Store each set, following [[Homelab - Manage secrets]]:
   - `make secret-set SECRET=alerting KEYS="smtpHost smtpUsername smtpPassword emailFrom emailTo slackWebhook slackChannel healthchecksUrl"`
   - `make secret-set SECRET=apps/notification-service KEYS="SLACK_BOT_TOKEN SMTP_HOST SMTP_USERNAME SMTP_PASSWORD SMTP_SENDER"`
   - `make secret-set SECRET=llm-gateway KEYS="NVIDIA_API_KEY GROQ_API_KEY GEMINI_API_KEY"`
   - `make secret-set SECRET=mcp/grafana KEYS="token"`
3. Check: `make status` → every application `Synced` and `Healthy`.

## If it goes wrong
- A worker fails to join: run `make servers` again once the control plane is `Ready`.
- The secret store says "unable to create client": OpenBao isn't configured yet, run `make openbao`.
- Anything else: [[Homelab - Troubleshooting]].

## Why it works
- [[Homelab servers]], [[Homelab deployment]] (seeding), [[Homelab secrets]], [[Homelab gateway and sign-in]].
