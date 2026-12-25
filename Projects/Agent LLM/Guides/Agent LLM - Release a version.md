---
type: guide
project: "[[Agent LLM]]"
tags: [guide, agent-llm]
updated: 2026-12-25
---

# Agent LLM - Release a version

> Tag main; CI publishes the image and chart, then asks homelab-infra to deploy it.

**Where:** `agent-llm` · **All guides:** [[Agent LLM guides]]

1. Bump `version` in `pyproject.toml`, then:

   ```bash
   uv lock
   ```

2. Open the pull request `Release X.Y.Z` from develop to main and merge it.

3. Tag main:

   ```bash
   git fetch origin && git tag vX.Y.Z origin/main && git push origin vX.Y.Z
   ```

4. Watch the release:

   ```bash
   gh run list -R <owner>/agent-llm --limit 1
   ```

   The image is built, scanned, signed and published, then the chart.

5. If its last job, "Ask for the deployment", failed, ask for it yourself:

   ```bash
   make deploy APP=agent-llm VERSION=X.Y.Z
   ```

   ```bash
   gh workflow run promote.yml -R <owner>/homelab-infra -f app=agent-llm -f version=X.Y.Z
   ```

A LiteLLM upgrade changes the Dockerfile's image tag and digest and the `litellm[proxy]` pin together.

---

## Why it works
- [[Homelab - Release an app]] · [[GitOps and Argo CD]]
