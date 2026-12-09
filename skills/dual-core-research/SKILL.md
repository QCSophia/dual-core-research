---
name: dual-core-research
description: Apply the Dual-Core Research Architecture. Use when planning research, collecting or synthesizing literature, constructing a research design, preparing DSH execution taskbooks, analyzing DSH results, conducting independent reviews, controlling scientific plan changes, or diagnosing unreliable tool invocations.
---

# Dual-Core Research Skill

## Locate the protocol repository before reading resources

Resolve and verify the absolute protocol repository root (`PROTOCOL_ROOT`) before reading any referenced file. On the user's Windows workstation, the configured location is `F:\\Research\\00_Global\\dual-core-research`. Verify the directory and required files exist. Do not resolve protocol paths relative to the installed Skill junction or the current working directory.

If the configured root is unavailable, inspect the actual target of the installed Skill junction/symlink or ask for the correct checkout location. Do not repeatedly retry an unchanged missing path. Expand every repository-relative resource path against the verified `PROTOCOL_ROOT`.

## Resource map

| Purpose | Repository path |
|---|---|
| Repository instructions | `AGENTS.md` |
| Architecture | `architecture/overview.md` |
| Handoff | `protocols/handoff.md` |
| Taskbook | `protocols/taskbook.md` |
| Experiment records | `protocols/experiment.md` |
| Independent review | `protocols/review.md` |
| Change control | `protocols/change-control.md` |
| Tool invocation reliability | `protocols/tool-invocation-reliability.md` |
| Taskbook template | `templates/research-taskbook.md` |
| Execution report template | `templates/execution-report.md` |
| Review report template | `templates/review-report.md` |

## Default role split

- Codex is the Research & Intelligence Core: literature, theory, research design, taskbooks, independent result analysis and decisions.
- DSH is the Research & Execution Core: implementation, local compute, experiments, logs, raw outputs and execution reports.

## Workflow

1. Clarify the research question and deliverable.
2. Gather and qualify evidence; distinguish source facts from inference.
3. State hypotheses, assumptions, scientific definitions and uncertainty.
4. Design controls, baselines, repetitions, metrics and acceptance/rejection criteria.
5. Create a versioned taskbook using `templates/research-taskbook.md` under `PROTOCOL_ROOT`.
6. Handoff to DSH using `protocols/handoff.md` under `PROTOCOL_ROOT`.
7. Before significant tool execution, apply `protocols/tool-invocation-reliability.md`: validate arguments, avoid NUL bytes and ambiguous escaping, classify failures, and use idempotency-aware retries.
8. DSH executes without silently changing scientific semantics.
9. Analyze returned evidence independently using `protocols/review.md`.
10. Record material scientific changes using `protocols/change-control.md`.

## Required output discipline

- Label facts, assumptions, hypotheses, observations and interpretations separately.
- Never invent execution status or results.
- Distinguish argument-binding failure, process-launch failure, program failure and scientific/data-validation failure.
- Never claim a process ran if the host rejected its arguments before launch.
- Identify missing evidence and blockers explicitly.
- Preserve taskbook versions and artifact references.
- Do not claim an experiment validates a hypothesis solely because it ran successfully.

Read the relevant protocols and templates from the verified `PROTOCOL_ROOT`.