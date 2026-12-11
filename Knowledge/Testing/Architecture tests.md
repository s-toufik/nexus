---
type: concept
domain: Testing
level: intermediate
tags: [concept, testing, architecture]
updated: 2026-12-11
---

# Architecture tests

> Checks on the *structure* of the code, not its behaviour: "the domain imports no framework", "the application imports no web library", "this folder imports only its own framework". They fail the build when a layer boundary is crossed.

## Why it matters
Layers erode one convenient import at a time; reviews miss it. A test makes the architecture a rule the build enforces, so the design described in the README stays true.

## How it works
- Read every module's imports and check them against rules per layer: `domain` → nothing outside the standard library and itself; `application` → domain and its ports; adapters may import libraries; only the composition root wires frameworks.
- With [import-linter](https://import-linter.readthedocs.io/), the rules are **contracts** in `.importlinter`, an INI file at the project's root (`[importlinter]`, then one `[importlinter:contract:<id>]` section per contract), and `lint-imports .importlinter` checks it:
  - `layers` — higher layers may import lower ones, never the reverse (`adapter` > `application` > `domain`);
  - `forbidden` — these modules never import those (`domain` → `fastapi`), with `ignore_imports` for the allowed exceptions and `allow_indirect_imports` to look at direct imports only;
  - `independence` — sibling packages never import each other (inbound adapters).
- `include_external_packages = true` lets a contract name a third-party package (`fastapi`, `pydantic`). An installed package is one node, so a library you need to split by module (allow `pycraftcore.dag`, forbid `pycraftcore.outbox`) goes in `root_packages` too.
- Hand-written tests that parse imports with `ast` do the same job but each project re-implements the walker; ArchUnit plays this role in Java.

## In our projects
Every Python project keeps its rules as import-linter contracts in `.importlinter`, run by `make imports` (`uv run lint-imports .importlinter`), `make check`, a pre-commit hook and a CI step; they replaced the `tests/architecture/test_boundaries.py` files on 2026-12-11 ([[Python projects - Import contracts with import-linter.excalidraw|the drawing]]):
- [[Agent runtime]]: no LangChain, LangGraph, MCP, A2A SDK or web framework in the core; inbound adapters independent; only the A2A adapters use the SDK; LangGraph nodes only delegate ([[Agent runtime layers]]).
- [[Agent toolbox]]: no agent or LangChain imports; MCP and the web only through pycraftcore's ports ([[Agent toolbox layers]]).
- [[Tasker]] and [[Notification service]]: the layers, a domain that uses only pure pycraftcore helpers, web frameworks only in `bootstrap/application/`.
- [[Web framework benchmark]]: each framework folder imports only its own framework; the benchmark never imports the shop ([[Web framework benchmark design]]).
- [[pycraftcore]]: ports and schemas never import adapters; configuration models stay plain dataclasses.

## Check yourself
1. Write the rule that keeps the domain free of frameworks as a sentence a test could check.
> [!success]- Answer
> "No module under `domain` imports anything outside the standard library and `domain` itself." As a contract: `type = "forbidden"`, `source_modules = ["<service>.domain"]`, `forbidden_modules = ["fastapi", "pydantic", …]`.
2. Why is this better than a code-review checklist?
> [!success]- Answer
> It runs on every commit and never gets tired: a forbidden import fails the build at once, with the module's name. A checklist relies on a reviewer noticing one convenient import among hundreds of lines.
3. Which contract type keeps two inbound adapters from importing each other, and which keeps `application` from importing `adapter`?
> [!success]- Answer
> `independence` for siblings that must not know each other; `layers` (`adapter` > `application` > `domain`) for the direction between rings. A `forbidden` contract could do the second too, but `layers` states the whole order at once.

## Go further
- [import-linter: contract types](https://import-linter.readthedocs.io/en/stable/).
- [Neal Ford et al., *Building Evolutionary Architectures*: fitness functions](https://evolutionaryarchitecture.com/).
