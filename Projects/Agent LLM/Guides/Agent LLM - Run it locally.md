---
type: guide
project: "[[Agent LLM]]"
tags: [guide, agent-llm]
updated: 2026-12-25
---

# Agent LLM - Run it locally

> Start the gateway on your Mac and see the LiteLLM configuration it renders.

**Where:** on your Mac, in `agent-llm` · **All guides:** [[Agent LLM guides]]

1. Install:

   ```bash
   make install_dev
   ```

   ```bash
   uv sync --group dev
   ```

2. Copy `.env.example` to `.env`; set `LITELLM_MASTER_KEY` (starting with `sk-`) and the provider keys you have.

3. See the configuration rendered from the catalog:

   ```bash
   make render
   ```

   ```bash
   uv run python -c "from bootstrap.container import GatewayContainer; print(GatewayContainer.from_environment().render_gateway_config())"
   ```

   It prints LiteLLM's YAML: one model group per chat model, its fallbacks as ordered deployments.

4. Start it on port 4000:

   ```bash
   make run
   ```

   ```bash
   uv run python -m bootstrap.application.gateway_application
   ```

5. List the models:

   ```bash
   curl -s -H "Authorization: Bearer <password>" http://127.0.0.1:4000/v1/models
   ```

   The chat models in menu order, then `whisper` and `voice`.

Without `DATABASE_URL` it serves models with the master key only, and the PyPI package has no admin UI (`.env.example` turns it off).

---

## Why it works
- [[Agent LLM layers]] · [[LiteLLM]]
