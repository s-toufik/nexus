---
type: concept
domain: ai
level: intermediate
tags: [concept, ai, agents]
updated: 2026-11-25
---

# Tool descriptions

> A tool's description is the only manual the model gets. Write it for how it is read: a catalogue line first, then a few rules. What the model needs to *choose* between options belongs in the prompt, not deep inside one description.

## Why it matters
- The model picks and calls a tool from its name, its schema and its description alone. A vague description means the wrong tool, a wrong argument, or a tool never used.
- Descriptions cost tokens on every call that carries them, and they grow quietly when they are generated: one stub per tool, a list of agents.

## How it works
- **Read in layers.** A client rarely shows everything. In [[Agent runtime]], the planner sees a signature and the *first sentence*, and the act prompt one line per tool. Only the tools of the current plan step go with their full definitions. So the first sentence must say what the tool is for, on its own and short: one sentence, under about 160 characters.
- **Rules, not reference.** After the lead, a few imperative lines: when to use the tool, how to call it, what comes back, what to do first. The arguments are already documented in the schema.
- **Constant size.** A description that mentions other things (tools, agents) names them, and leaves their documentation where it already is: in each tool's own schema.
- **One owner.** How to use a tool belongs to its description. Generic prompts that repeat it drift, and charge every agent, even those without the tool.
- **Choosing belongs to the prompt.** What the model must decide between (which agent owns what) is its own prompt section, refreshed like the tools. A discovery tool would come too late in a plan-then-approve agent: tools run only in an approved plan, so the model would need an approval before it knows whom to plan for.

## In our projects
- [[Agent toolbox sandbox]]: `python_executor`'s description is a lead sentence, five rules and two lists, the modules and the names of the callable tools. About 1.5k characters for any scope. It used to be one Python stub per tool, return shapes included.
- [[Agent runtime agents]]: the supervisor's agents were listed inside `delegate_tasks`'s description, which catalogues cut to "Hand tasks to other agents.". Now the plan and act prompts carry an `{agents}` section built from the agents' A2A cards.
- [[LLM fundamentals]]: what tool definitions cost on the homelab, and how the catalogue was cut down.

## Pitfalls we met
- The supervisor "didn't know" agents that had been in its tool all along: they came after the first sentence.
- The same `python_executor` guidance lived in three places (the tool and two runtime prompts) and drifted: the prompts still mentioned Confluence.

## Check yourself
1. Why can't the planner rely on the last lines of a tool's description?
> [!success]- Answer
> It never sees them: the planning catalogue shows a signature and the first sentence. Only a plan step sends full definitions, and only for its own tools, which is too late to choose.

2. Why does `python_executor`'s description list the callable tools by name only?
> [!success]- Answer
> Their parameters are in their own schemas, and their return shapes can be huge (external MCP tools). Names keep the description the same size for any scope. The rule "look at the data shape with one small call first" replaces guessing from a shape.

3. Why is the list of agents a prompt section and not a `list_agents` tool?
> [!success]- Answer
> Tools run only in an approved plan. Discovering the agents would need a plan and an approval before the real plan, and "which agents can you call?" couldn't be answered directly. The agents are already discovered from their A2A cards; the list only had to reach the prompt.

## Go further
- [Anthropic: Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents) — naming, descriptions and token-efficient results.
- [[Model Context Protocol]] — where tools and their schemas come from.
