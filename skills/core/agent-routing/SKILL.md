---
name: agent-routing
description: Select the smallest safe workflow, context envelope, model effort, skills, and verification depth for a software change.
---

# Agent routing

Use this skill at the start of a non-trivial task or when the task changes scope.

## Route the task

1. Identify the requested outcome, constraints, repository, branch, and existing changes.
2. Read local instructions and discover the stack only as far as needed.
3. Classify the work as greenfield, brownfield, hybrid, bug, feature, refactor, spike, or operational investigation.
4. Score the highest applicable signals: ambiguity, blast radius, data/security risk, operational risk, verification difficulty, and value of independent review.
5. Select L0–L3 from `docs/workflow.md` and load only the skills required by that level and technology.

## Keep context small

- Start with the task, rules, status/diff, relevant files, and chosen workflow.
- Prefer summaries of logs and test output; retain the command and result needed to reproduce the conclusion.
- Do not load all skills, historical sessions, technology packs, or full documentation by default.
- Read a reference only when a current decision depends on it.

## Route effort

- Use the cheapest adequate model and tools for discovery, file search, summarization, and focused edits.
- Escalate to a stronger model or independent reviewer for ambiguous design, security, cross-cutting changes, production impact, or weak verification evidence.
- Use remote documentation for versioned facts and local tools for local state.
- Never use a stronger model as a substitute for tests, logs, diff review, or human approval.

## Output

Record the selected level, reasons for escalation or restraint, skills loaded, checks run, and remaining uncertainty. Re-route when new evidence increases risk.
