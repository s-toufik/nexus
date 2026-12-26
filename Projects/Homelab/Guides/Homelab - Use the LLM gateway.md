---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab, ai]
updated: 2026-12-25
---

# Homelab - Use the LLM gateway

> Check agent-llm, call it, open its admin UI, change a provider key or rotate a client's key.

**Where:** your Mac in homelab-infra, then the browser · **All guides:** [[Homelab guides]]

## 1. Check it runs
1. Run: `kubectl --context homelab -n apps get pods -l app.kubernetes.io/name=agent-llm` → one pod `Running`.
2. Run: `kubectl --context homelab -n apps logs job/$(kubectl --context homelab -n apps get jobs -o name | grep agent-llm-clients | tail -1 | cut -d/ -f2)` → `Client keys: agents kept, open-webui kept`.

## 2. Call it
1. Run: `kubectl --context homelab -n apps port-forward svc/agent-llm 14000:80`
2. Run, in a second terminal: `KEY=$(kubectl --context homelab -n apps get secret agent-llm-keys -o jsonpath='{.data.LLM_KEY_OPEN_WEBUI}' | base64 -d)`
3. Run: `curl -s -H "Authorization: Bearer $KEY" http://127.0.0.1:14000/v1/models` → the chat models, then `whisper` and `voice`.
4. Ask with thinking on: [[Agent LLM - Call it]], against `http://127.0.0.1:14000`.

## 3. Open the admin UI
1. Run: `make login`
   - raw: `BAO_ADDR=https://bao.<tailnet> bao login -method=oidc`
2. Run: `BAO_ADDR=https://bao.<tailnet> bao kv get -mount=kv -field=UI_PASSWORD apps/agent-llm`
3. Open `https://llm-gateway.<tailnet>/ui/`, or **LLM gateway** on the Platform page; sign in with Keycloak, then as `admin` with that password.
4. Check: the models, the keys `agents` and `open-webui`, their spend and request logs.

## 4. Change a provider key
1. Run: `make secret-set SECRET=llm-gateway KEYS="GROQ_API_KEY"`
2. Run: `kubectl --context homelab -n apps annotate externalsecret agent-llm-keys force-sync=$(date +%s) --overwrite` → Reloader restarts agent-llm.

## 5. Rotate a client's key
1. Run: `make login`
2. Run: `BAO_ADDR=https://bao.<tailnet> bao kv patch -mount=kv apps/llm-client LLM_GATEWAY_API_KEY="sk-$(openssl rand -base64 48 | tr -dc 'A-Za-z0-9' | head -c 40)"`; for Open WebUI, `open-webui/llm-client`.
3. Check, after the next `agent-llm-clients` run: `agents created` in its log, and the agents restarted by Reloader.

## If it goes wrong
- A model answers as another provider: the call fell back; read `x-agent-llm-model` (the chat shows it as **Answered by**) and the deployment failure metrics ([[Agent LLM thinking on demand]]).
- `401` for a client: its key is not registered yet; wait for the next `agent-llm-clients` run, or read its log.
- The pod waits: the `agent-llm-migrations` job must finish first; read its log.

## Why it works
- [[Agent LLM]], [[Agent LLM client keys]], [[Homelab LLM and agent]].
