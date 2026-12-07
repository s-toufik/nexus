---
type: decisions
project: "[[Agent evaluation]]"
tags: [agent-evaluation, decisions]
updated: 2026-12-06
---

# Agent evaluation decisions

Newest first.

## Evaluation as a separate program over HTTP (2026-11-15)
- **Decision:** `agent_evaluation` moved out of [[Agent runtime]] into its own repository, and tests a running agent from outside, with code checks first and a judge model second, several runs per case.
- **Why:** evaluates what's deployed, including the model's behaviour; repeated runs expose flakiness; a separate repository can't accidentally import the agent's internals.
