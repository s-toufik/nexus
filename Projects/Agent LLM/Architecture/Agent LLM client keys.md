---
type: architecture
project: "[[Agent LLM]]"
order: 3
tags: [agent-llm, architecture, security]
updated: 2026-12-25
---

# Agent LLM client keys

> Every client has its own key, made in OpenBao and registered in the gateway by a cron job. The master key never leaves the gateway.

Previous: [[Agent LLM thinking on demand]]

## From OpenBao to the gateway
```text
 agent-llm-keys (homelab component)                         agent-llm
 PushSecret + password generator, prefix sk- ──► OpenBao   ┌──────────────────────┐
   apps/agent-llm         LITELLM_MASTER_KEY, UI_PASSWORD   │ cron job clients     │
   apps/llm-client        LLM_GATEWAY_API_KEY  (agents)  ──►│  every 5 minutes:    │
   open-webui/llm-client  LLM_GATEWAY_API_KEY  (Open WebUI) │  key known? keep     │
                                │                           │  else delete alias,  │
                 ExternalSecret │                           │  generate with value │
                                ▼                           └──────────────────────┘
        agent-llm-keys · llm-client-secrets · open-webui-llm-client  (Secrets)
```

- The PushSecret's template adds `sk-`, which LiteLLM requires, before the value reaches OpenBao.
- The job asks `GET /key/info?key=…`: a known key is kept. An unknown one is a new or rotated value: the job deletes the alias's old key and generates the new one with that value and the metadata `managed_by: agent-llm`.
- Rotating is changing the secret in OpenBao; the job registers the new value at its next run, and Reloader restarts the clients.
- It is a cron job, not a sidecar, because the app chart gives cron jobs the app's secrets.

## Check yourself
1. Why not give every client the master key?
> [!success]- Answer
> The master key can create and delete keys and read all spend. A leaked client key is cut off alone by deleting its alias; a leaked master key is the whole gateway.

## Go further
- [LiteLLM virtual keys](https://docs.litellm.ai/docs/proxy/virtual_keys)
