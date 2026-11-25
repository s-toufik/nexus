---
type: architecture
project: "[[Agent toolbox]]"
order: 2
tags: [agent-toolbox, architecture, security]
updated: 2026-11-25
---

# Agent toolbox sandbox

> `python_executor` runs model-written code in **its own process**, with a module allowlist, 256 MB of memory, a hard timeout and at most 8 runs at once, confined to the working directory. With `SANDBOX_TOOL_ACCESS=true` the code can call the other tools as functions, through a bridge back to the toolbox.

Previous: [[Agent toolbox layers]] · Next: [[Agent toolbox republished tools]]

## Why code at all
Analysis tasks ("revenue growth per region, as a chart") would take many tool calls and copy data through the model's context. One program does it in one call, and the data never transits the model:
```python
import pandas as pd
rows = users_tables(query="SELECT country, COUNT(*) AS users FROM users GROUP BY country")
df = pd.DataFrame(rows["rows"])
file_writer(file_path="users_by_country.csv", data=df.to_csv(index=False))
result = df.sort_values("users", ascending=False).head(3).to_dict("records")
```

## How the model learns to use it
The tool's description is all the model reads about it, and catalogues often show only its first sentence ([[Tool descriptions]]). So it's built in three parts by `PythonToolDescription`, and stays about 1.5k characters for any scope:
```text
lead     Run Python in a sandbox for heavy analysis and bulk tool calls: the other tools are
         functions inside the code, and their results stay out of your context.
rules    call a tool with keyword arguments (ToolError on failure) · heavy work, return a summary
         or a path · look at a tool's data shape first: one small direct call or a short script ·
         JSON arguments · assign result · files in the working directory
lists    Modules: pandas, numpy, … · Tools callable in code: <the scope's tool names>
```
The names come live from the scope's catalogue, so a republished tool that joins or leaves shows at the next `tools/list`. Their parameters are in their own schemas: listing signatures and return shapes here made the description grow with every tool.

## How it's contained
| Limit | Stops |
|---|---|
| Separate process | A crash or infinite loop killing the server |
| Module allowlist (pycraftcore's `PYTHON_ALLOWLIST`: pandas, numpy, matplotlib, datetime…) | `import os, subprocess, socket` — shelling out, raw network |
| 256 MB memory, timeout, 8 concurrent runs | Resource exhaustion |
| Working directory | Reading `/etc`, writing outside the agent's folder |
| Tool calls only through `SandboxToolBridge` (pycraftcore `HostBridgeServer`) | Reaching backends except through validated tools |
| The pod's NetworkPolicy, no Kubernetes token, hardened pod | Everything else, if the above fail ([[Homelab LLM and agent]]) |
A Python-level sandbox is *not* a security boundary on its own — Python is too dynamic. That's why it's one layer among several ([[AI agents and sandboxing]], [[Least privilege and defence in depth]]).

## Errors the model can fix
On failure, the result keeps what the code printed before failing and a traceback **of its own lines only** (internal frames removed), so the model sees `line 3: rows[5] IndexError` and corrects it.

## Check yourself
1. Why is "data never transits the model" a cost *and* a privacy win?
> [!success]- Answer
> Cost: thousands of rows are handled in the sandbox and only the small result goes back, so the model reads a few tokens instead of the whole data set. Privacy: rows the model never sees can't leak through its answer or the provider's logs (NVIDIA's API by default).
2. Name two ways sandboxed code could still cause harm, and which layer stops each.
> [!success]- Answer
> Any two of: sending data out to the internet with a tool or an allowed module (only plan approval and the screen step stop it, since the fence allows the internet); exhausting resources with a huge loop or allocation (the 256 MB limit, the timeout and the 8-run cap); writing or deleting files in the working directory (only that directory is reachable); changing data through the MCP tools (their read-only accounts); escaping Python's allowlist through its dynamism (the separate process, the hardened pod with no Kubernetes token, and the NetworkPolicy).

3. Why does the description tell the model to look at a tool's data shape first, instead of giving it the return shape?
> [!success]- Answer
> Return shapes of republished tools can be huge and nested, and a cut shape is wrong exactly where the code needs it. One small call (a direct call with a small limit, or a script that returns one item) shows the real data at a fixed, small cost, and the description stays the same size for any scope.

## Go further
- [[pycraftcore runtime sandbox]] — how the runner is built.
- [Simon Willison: the lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/).
