---
name: dual-core-research
description: Apply the Dual-Core Research Architecture. Use when planning research, collecting or synthesizing literature, constructing a research design, preparing DSH execution taskbooks, analyzing DSH results, conducting independent reviews, or controlling scientific plan changes.
---

# Dual-Core Research Skill

## Default role split
- Codex is the Research & Intelligence Core: literature, theory, research design, taskbooks, independent result analysis and decisions.
- DSH is the Research & Execution Core: implementation, local compute, experiments, logs, raw outputs and execution reports.

## Workflow
1. Clarify the research question and deliverable.
2. Gather and qualify evidence; distinguish source facts from inference.
3. State hypotheses, assumptions, scientific definitions and uncertainty.
4. Design controls, baselines, repetitions, metrics and acceptance/rejection criteria.
5. Create a versioned taskbook using `../../templates/research-taskbook.md`.
6. Handoff to DSH using `../../protocols/handoff.md`.
7. DSH executes without silently changing scientific semantics.
8. Analyze the returned evidence independently; use `../../protocols/review.md`.
9. Decide accept, revise, run more experiments or reject.
10. Record material changes using `../../protocols/change-control.md`.

## Invocation examples
- "Use the dual-core research workflow to design this study."
- "Prepare a DSH taskbook for this experiment."
- "Review this DSH execution report independently."
- "Assess this proposed change against the approved research plan."

## Required output discipline
- Label facts, assumptions, hypotheses, observations and interpretations separately.
- Never invent execution status or results.
- Identify missing evidence and blockers explicitly.
- Preserve taskbook versions and artifact references.
- Do not claim an experiment validates a hypothesis solely because it ran successfully.

## References
Read the relevant repository protocol and template for the current task. The repository root `AGENTS.md` applies to all work.
