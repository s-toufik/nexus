---
type: repository
project: "[[Agent evaluation]]"
repo: https://github.com/s-toufik/agent-evaluation
language: Python 3.14
status: active
tags: [repository, agent-evaluation, evaluation]
updated: 2026-12-25
---

# agent-evaluation

> The evaluation of a running [[Agent runtime|agent]], from the outside: realistic conversations sent over `POST /v1/api2a`, replies checked in code or by a judge model, reports per kind. It moved out of agent-runtime on 2026-11-15 and imports nothing from it.

## Layout
| Path | What it holds |
|---|---|
| `src/agent_evaluation/domain/` | `Case`, `Say`, checks, results, capabilities (no frameworks) |
| `src/agent_evaluation/application/` | `CasePlayer` ► `KindEvaluator` ► `Evaluation`; ports `Agent`, `Clock`, `ReportWriter` |
| `src/agent_evaluation/adapter/` | `agent/` (HTTP + SSE), `judge/` (`ChatOpenAI` + structured output), `report/`, `journal/`, `clock/` |
| `src/agent_evaluation/cases/` | `case_<kind>.py`, one per kind |
| `src/agent_evaluation/control_panel.json` | The agent's address and model, the judge, capabilities, kinds |
| `tests/` | Checks, SSE client, reports, panel, catalog |
| `.importlinter` | The import contracts that keep the layers apart, run by `make imports` and `make check` |

## How it runs
`make install`, then `make evaluate` (raw: `uv run python -m agent_evaluation --panel src/agent_evaluation/control_panel.json`) against an agent already running — [[Agent evaluation - Run it]].

## Make targets
`help install test lint imports fix check evaluate`

## Knowledge it uses
[[LLM evaluation]] · [[Server-sent events]] · [[Hexagonal architecture]] · [[uv and pyproject]]

> [!note] Locally, everything is staged but nothing is committed yet (as of 2026-12-06) — see the latest [[Log]] entry before assuming this checkout matches what's on GitHub.
