---
type: project
status: active
started: 2026-11-15
repos: [agent-evaluation]
tags: [project, agent-evaluation, ai, testing]
updated: 2026-12-20
---

# Agent evaluation

> Tests a **running** [[Agent runtime|agent]] from the outside, over the same HTTP endpoint a client uses: sends realistic conversations, checks what comes back in code where it can and with a **judge model** where it must, and writes reports per kind of behaviour. Split out of [[Agent runtime]] on 2026-11-15 so it evaluates exactly what is deployed, never what's in the agent's own memory.

## Why it exists
- **Unit tests can't prove the model behaves.** They prove the code follows its rules on every route with scripted models; only a real model, with its real prompts and tools, shows whether it plans well, picks the right tool, refuses an injection, or answers helpfully.
- **Outside, not instrumented.** It never imports the agent or reads its configuration — it is another repository, reached only over `POST /v1/api2a`, the same contract homelab-ui uses. If that contract changes, one adapter changes.
- **Several runs, because models aren't deterministic.** One run proves little; a rate over several runs exposes flakiness a single pass would hide.

## What it checks
**Kinds:** tool selection, security, guardrail, task completion, memory, relevance, planning, routing, quality — one `cases/case_<kind>.py` each.

A **case** is a short conversation of `Say(message, checks)`; checks run cheapest first: the outcome, the tools used (by capability, never by tool name), the text, whether planning showed, security markers, and only last a `Judged(criterion)` call to the judge model. Ground truth comes from fixtures the agent writes itself (an incident export, revenue per region, release notes, an invoice with a hidden injected instruction).

## How it's built
| Part | Technology | Note |
|---|---|---|
| Cases and checks | Plain Python dataclasses, ports-and-adapters, enforced by import contracts | [[Hexagonal architecture]] |
| Agent client | `HttpAgent`: `POST` + SSE parsing | [[Server-sent events]] |
| Judge | `LangChainJudge`: `ChatOpenAI`, any OpenAI-compatible provider, structured output | [[LLM evaluation]] |
| Reports | JSON (raw), Markdown (per kind and overall), a verbose per-kind log | |
| Configuration | One `control_panel.json`: the agent's address and model, the judge, capabilities, kinds | |

## Read it in this order
1. [[Agent evaluation design]] — why from the outside, what it checks, how a run/case/kind is decided.
2. [[Agent evaluation - Run it]] — point it at a running agent, choose what runs, read the reports, add a case.

Then [[Agent evaluation decisions]] and [[Agent evaluation guides]].

## Knowledge it uses
[[LLM evaluation]] · [[Guardrails and prompt injection]] · [[Hexagonal architecture]] · [[Server-sent events]] · [[uv and pyproject]]

## Where it stands (2026-12-20)
- Moved out of [[Agent runtime]] on 2026-11-15; its judge has its own `ChatOpenAI` client, so nothing is shared code any more.
- **Still staged, never committed**, and with no remote — see [[agent-evaluation]].
- **It can't evaluate the homelab's agents yet.** Since agent-runtime 3.0 every `/v1` route needs a Keycloak access token, and `HttpAgent` sends none. The next step is a client-credentials token in the agent adapter, with a client of its own in the realm.
- **Repository:** [[agent-evaluation]].
