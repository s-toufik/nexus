---
type: guide
project: "[[Tasker]]"
tags: [guide, tasker, agents]
updated: 2026-12-25
---

# Tasker - Call an agent from a workflow

> Ask an agent (the supervisor, or a specialist) from a workflow, on the model you choose, and pass its answer on.

**Where:** Tasker's editor, in your browser · **All guides:** [[Tasker guides]]

## 1. Find the agent's options
1. Read its card:
   - `curl https://homelab.<tailnet>/api/agents/<name>/.well-known/agent-card.json`
2. Check: `capabilities.extensions[0].uri` → the turn-options URI (below: `<turn-options>`); its `description` names the keys it reads. The models are agent-llm's (`<provider>/<model>`); without one, the agent uses its default.

## 2. Add an HTTP card
1. Connect it after the card whose output the prompt needs (the Trigger, for a scheduled report).
2. Fill it in:

| Field | Value |
|---|---|
| Method | `POST` |
| URL | `http://agent-<name>.apps.svc/a2a` (the supervisor: `agent-supervisor`); the `.svc` address makes the call carry tasker-service's token |
| Headers | `Content-Type` = `application/json`, `A2A-Version` = `1.0` |
| Timeout (s) | `600` |
| Body | the message below |

```json
{
  "jsonrpc": "2.0", "id": 1, "method": "SendMessage",
  "params": {"message": {
    "messageId": "tasker-{{ input.at }}",
    "role": "ROLE_USER",
    "parts": [{"text": "Your prompt.\nEach new line is written \n inside the string."}],
    "metadata": {
      "<turn-options>/autoApprove": true,
      "<turn-options>/model": "<model>",
      "<turn-options>/thinking": "none"
    }
  }}
}
```

3. Check: **Run** → the HTTP card's output has `status` `200` and `body.result.task.status.state` `TASK_STATE_COMPLETED`.

## 3. Branch on the answer
1. Add a Condition card after it: Path `body.result.task.status.state`, Operator `equals`, Value `TASK_STATE_COMPLETED`.
2. On `true`, read the answer: `{{ input.body.result.task.artifacts.0.parts.0.text }}`.
3. On `false`, read why: `{{ input.body.result.task.status.state }}` and `{{ input.body.result.task.status.message.parts.0.text }}`.

## If it goes wrong
- The card fails after 600 seconds: the agent took longer; ask for less, or a faster model.
- `body.error` instead of `body.result`: the body isn't a valid `SendMessage`; check the JSON and the `A2A-Version` header.
- The state is `TASK_STATE_INPUT_REQUIRED`: the agent waits for an approval or an answer. Set `autoApprove` to `true`, and end the prompt with "Do not ask me questions: decide and go on."
- The answer shows `{{ input.body… }}` as written: that path doesn't exist in the output; open the run's HTTP step to see what came back.

## Why it works
- [[Agent2Agent protocol]] — `SendMessage`, tasks and their states, the agent card.
- [[Tasker access and cards]] — placeholders, and why a JSON body's values are escaped.
- [[Tasker decisions]] — why there is no Agent card.
