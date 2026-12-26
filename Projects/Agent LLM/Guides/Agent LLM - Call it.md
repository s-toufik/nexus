---
type: guide
project: "[[Agent LLM]]"
tags: [guide, agent-llm]
updated: 2026-12-25
---

# Agent LLM - Call it

> Ask a model with or without thinking, and check which model answered.

**Where:** a running gateway (local, or the homelab's through a port-forward) · **All guides:** [[Agent LLM guides]]

1. Ask with thinking off:

   ```bash
   curl -s http://127.0.0.1:4000/v1/chat/completions -H "Authorization: Bearer <password>" -H "Content-Type: application/json" -d '{"model": "nvidia/nemotron-3.5-lightning-30b-a3b", "messages": [{"role": "user", "content": "17*23?"}]}'
   ```

   `usage.completion_tokens_details.reasoning_tokens` is `0`.

2. Ask with thinking on:

   ```bash
   curl -s http://127.0.0.1:4000/v1/chat/completions -H "Authorization: Bearer <password>" -H "Content-Type: application/json" -d '{"model": "nvidia/nemotron-3.5-lightning-30b-a3b", "reasoning_effort": "high", "messages": [{"role": "user", "content": "17*23?"}]}'
   ```

   Hundreds of reasoning tokens, and `reasoning_content` in the message.

3. See which model answered:

   ```bash
   curl -s -D - -o /dev/null http://127.0.0.1:4000/v1/chat/completions -H "Authorization: Bearer <password>" -H "Content-Type: application/json" -d '{"model": "groq/gpt-oss-20b", "messages": [{"role": "user", "content": "hi"}]}' | grep -i x-agent-llm-model
   ```

   `x-agent-llm-model: groq/gpt-oss-20b`; another name means a fallback answered. A streamed answer carries it too.

4. Try a level that doesn't exist:

   ```bash
   curl -s http://127.0.0.1:4000/v1/chat/completions -H "Authorization: Bearer <password>" -H "Content-Type: application/json" -d '{"model": "groq/gpt-oss-20b", "reasoning_effort": "max", "messages": [{"role": "user", "content": "hi"}]}'
   ```

   `400`: "reasoning_effort 'max' is not one of none, low, medium, high".

---

## Why it works
- [[Agent LLM thinking on demand]] · [[Reasoning effort]]
