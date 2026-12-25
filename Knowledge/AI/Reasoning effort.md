---
type: concept
domain: AI
level: intermediate
tags: [concept, ai, llm]
updated: 2026-12-25
---

# Reasoning effort

> How much a reasoning model thinks before it answers. The OpenAI API names it `reasoning_effort` (`none`, `low`, `medium`, `high`); other models switch thinking in their chat template.

## Why it matters
Thinking makes answers better on hard questions and slower and costlier on easy ones: the same model can answer "17×23" in 4 tokens or in 400. Letting the caller choose per request keeps quick questions quick.

## How it works
- **Effort level.** OpenAI-style APIs (Groq, Google's compatibility layer) take `reasoning_effort`; the model spends a matching thinking budget. Some models can't stop thinking and accept only `low` and up.
- **Template switch.** Open models served by vLLM, NVIDIA NIM or llama.cpp often think by default and turn it off with `chat_template_kwargs: {enable_thinking: false}`.
- **What comes back.** Reasoning tokens are counted in `usage.completion_tokens_details.reasoning_tokens`; some providers also return the text in `reasoning_content`.

## In our projects
[[Agent LLM]] takes one field and translates it per provider ([[Agent LLM thinking on demand]]); [[Agent runtime]] sends the turn's level; Open WebUI's Thinking menu sets it per message.

## Pitfalls
- Sending one provider's field to another is refused, and a refusal can trigger a silent fallback to a different model.
- A small model answers wrongly with thinking off more often than a large one.

## Check yourself
1. Why is thinking off by default in the homelab?
> [!success]- Answer
> Most chat turns and agent steps are short; thinking adds seconds and tokens to each. The user turns it on for the messages that need it.

## Go further
- [OpenAI reasoning models](https://platform.openai.com/docs/guides/reasoning)
