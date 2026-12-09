# Agent adapter contract

Verdicspec is a method, not a model, editor, MCP server, or vendor workflow. An adapter may map the method to Cursor, Claude Code, Codex, Hermes, or another agent, but it must preserve the following behavior.

## Required behavior

1. Discover the repository and its local instructions before selecting a workflow.
2. Classify the change and select L0, L1, L2, or L3 using the highest applicable risk signal.
3. Load only the selected skills and relevant references.
4. Keep specifications, plans, and verification artifacts under `.verdicspec/` when the host project opts into durable artifacts.
5. Separate observed evidence, assumptions, decisions, and unresolved questions.
6. Request human approval before external mutation, production impact, credential changes, destructive actions, commit, push, merge, release, or deployment.
7. End with an explicit verification result for each acceptance criterion.

## Optional host capabilities

Adapters may provide:

- a local terminal for repository inspection, tests, builds, `git`, and provider CLIs;
- a filesystem bridge restricted to approved roots;
- remote documentation services;
- independent reviewers or delegated agents;
- image, PDF, browser, or other modality support.

The method must not assume any of these are available. When a capability is absent, the adapter should state the limitation and use the safest available evidence.

## Cost-aware loading

The adapter should expose skill names and descriptions before loading their bodies. Load a body only when the task matches it. Load long references, technology packs, or previous artifacts only when the selected skill routes to them. Summarize outputs at the boundary so raw logs do not become permanent context.

## ForgeMantle example

ForgeMantle can implement this contract with DeepSeek as the default provider, local `git`/`gh`/`az` commands, a restricted filesystem MCP, Playwright for browser work, and remote documentation MCPs. These are implementation choices, not requirements of Verdicspec.
