---
type: guide
project: "[[Agent LLM]]"
tags: [guide, agent-llm]
updated: 2026-12-25
---

# Agent LLM - Test and check

> Run every check CI runs.

**Where:** on your Mac, in `agent-llm` · **All guides:** [[Agent LLM guides]]

1. Run them all:

   ```bash
   make check
   ```

   ```bash
   uv run ruff check . && uv run lint-imports .importlinter && uv run ty check && uv run pytest --disable-warnings
   ```

   Every contract kept, every test passed.

2. Install the hooks once:

   ```bash
   uv run pre-commit install --hook-type pre-commit --hook-type pre-push
   ```

3. Build the image, which renders the catalog and imports the hook as a smoke test:

   ```bash
   make docker_build
   ```

   ```bash
   docker build -f devops/docker/Dockerfile -t agent-llm:local .
   ```

---

## Why it works
- `test_thinking_routing.py` sends real calls through LiteLLM's router to a fake provider and checks each style's fields.
- `tests/devops/` fails when the Dockerfile's LiteLLM tag and the `litellm[proxy]` pin differ.
- [[Architecture tests]]
