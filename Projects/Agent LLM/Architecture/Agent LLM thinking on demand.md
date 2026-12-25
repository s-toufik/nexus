---
type: architecture
project: "[[Agent LLM]]"
order: 2
tags: [agent-llm, architecture, ai]
updated: 2026-12-25
---

# Agent LLM thinking on demand

> A caller asks for thinking with `reasoning_effort`; the gateway translates it for whichever provider ends up answering.

Previous: [[Agent LLM layers]] · Next: [[Agent LLM client keys]]

## The flow
```text
 Open WebUI menu "Thinking: High"
   └► chat-bridge agent_thinking=high ─► agent thinking=high ─► reasoning_effort=high
                                                                      │
 agent-llm  ThinkingHook.async_pre_call_hook          check the level (else 400)
            router picks a deployment (the model, or a fallback)
            ThinkingHook.async_pre_call_deployment_hook   shape for that provider
                                                                      │
        ┌──────────────────────────────┬───────────────────────────────┘
        ▼                              ▼
 switch (NVIDIA, local)         effort (Groq, Google)
 chat_template_kwargs:          reasoning_effort: high
   enable_thinking: true        (off: none, or the model's when_off)
```

| Style | Off (`none`) | On (`low`, `medium`, `high`) | Providers |
|---|---|---|---|
| `switch` | `enable_thinking: false`, no `reasoning_effort` | `enable_thinking: true` | NVIDIA, local |
| `effort` | `reasoning_effort: none`, or `when_off` | `reasoning_effort` as asked | Groq, Google |

- No `reasoning_effort` means `none`: thinking is off unless asked.
- Groq's gpt-oss models can't stop reasoning, so their `when_off` is `low`.
- Speech calls are left alone.

## Measured (2026-12-25, "17×23?")
| Model | Off | High |
|---|---|---|
| `groq/gpt-oss-20b` | 10 reasoning tokens | 50 |
| `nvidia/nemotron-3.5-lightning-30b-a3b` | 0 | about 400 |
| `google/gemini-3.5-flash-lite` | 0 | about 200 |
| `local/qwen3.5-0.8b` | 0, and a wrong answer | 1,000 characters of reasoning, the right answer |

Each answered itself: `x-litellm-model-api-base` named its own provider.

## Check yourself
1. Why shape the request after the router picks the deployment, not before?
> [!success]- Answer
> Before routing, only the asked model is known. A fallback may be another provider with another dialect: sending NVIDIA's `chat_template_kwargs` to Groq is refused, which itself triggers a fallback. Shaping per attempt gives each provider its own field.
2. A user picks a Groq model and gets an answer that says it is Nemotron. Where do you look?
> [!success]- Answer
> The response header `x-litellm-model-api-base` and the deployment failure metrics: Groq refused the call and the router fell back to NVIDIA. That was the bug that started this project.

## Go further
- [LiteLLM reasoning content](https://docs.litellm.ai/docs/reasoning_content)
