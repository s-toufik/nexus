---
type: guide
project: "[[Homelab]]"
tags: [guide, homelab, ai]
updated: 2026-12-24
---

# Homelab - Talk with the agents

> Chat with the homelab's agents in Open WebUI, signed in with Keycloak.

**Where:** the browser, then your Mac in homelab-infra · **All guides:** [[Homelab guides]]

## 1. Sign in
1. Open `https://chat.<tailnet>`, or **Chat** under Apps on `https://homelab.<tailnet>/platform`.
2. Pick **Continue with Keycloak**.
3. Check: the chat opens; the first sign-in makes your Open WebUI account, admin for `homelab-admins`.

## 2. Check that it runs
1. Run: `kubectl --context homelab -n chat get pods` → `open-webui-0` `Running`.
2. Run: `kubectl --context homelab -n apps get pods -l app.kubernetes.io/name=chat-bridge` → one pod `Running`.
3. Run: `kubectl --context homelab -n apps port-forward svc/chat-bridge 18006:80`
4. Run, in a second terminal: `curl -s http://127.0.0.1:18006/v1/models` → one model per agent: `supervisor`, `observation`, …

## 3. Ask
1. Pick an agent in the model list, ask *"Compute 2 to the power of 20 with Python"*.
2. Check: its progress shows as thinking, then the answer streams.

## If it goes wrong
- `400` on signing in, no model, or `no role`: [[Homelab - Troubleshooting]].
- Restart chat-bridge: `make restart APP=chat-bridge`
  - raw: `kubectl --context homelab -n apps rollout restart deploy/chat-bridge`

## Why it works
- [[Homelab UI chat]] — Open WebUI, chat-bridge and the token they pass on.
- [[Homelab UI page - Chat]] — what each part of the chat shows.
- [[Access tokens and resource servers]], [[OpenAI-compatible API]].
