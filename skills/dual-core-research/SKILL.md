---
name: dual-core-research
description: Apply the Dual-Core Research Architecture. Use when planning research, collecting or synthesizing literature, constructing a research design, preparing DSH execution taskbooks, analyzing DSH results, conducting independent reviews, or controlling scientific plan changes.
---

# Dual-Core Research Skill

## Locate the protocol repository before reading resources

This skill depends on the full protocol repository. Installing or linking only the skill directory does not place `protocols/`, `templates/`, or `architecture/` beside the installed skill.

1. Resolve one absolute repository root, called `PROTOCOL_ROOT` below. Prefer the path explicitly configured by the user or the project's instructions. On the current Windows workstation, the configured location is `F:\Research\00_Global\dual-core-research`; verify that it exists before using it. DSH may not load Codex's global instructions, so use this verified workstation location when no other root is configured.
2. If no configured root is accessible, locate the full checkout. When starting from an installed junction or symbolic link, inspect and resolve its actual target before deriving the repository root from the source skill directory. Do not derive the root from the apparent installation path. In PowerShell, `Get-Item -LiteralPath '<installed-skill-directory>' | Select-Object FullName, LinkType, Target` reveals a junction target. A copy of the skill without the full repository is insufficient.
3. Verify that the candidate root contains `AGENTS.md`, `skills/dual-core-research/SKILL.md` with this skill's name, `architecture/overview.md`, `protocols/handoff.md`, `protocols/review.md`, and `templates/research-taskbook.md`. Check every additional resource required by the current task before reading it.
4. Interpret resource paths in this skill and the protocol documents relative to the verified `PROTOCOL_ROOT`, unless a document explicitly specifies another base. Expand each path to an absolute path before calling a file-reading tool. Do not traverse parent directories from the installation alias or infer the root from the current working directory.
5. After a `not found` result, recheck the root and path before retrying. Do not repeat an unchanged missing path, create placeholder protocol files, or claim that unread standards were loaded. If the repository is unavailable, report the attempted paths and continue only work that does not depend on those files.

For this workstation, the review and handoff paths resolve to:

- `F:\Research\00_Global\dual-core-research\protocols\review.md`
- `F:\Research\00_Global\dual-core-research\protocols\handoff.md`

## Resource map

All entries below are relative to the verified `PROTOCOL_ROOT`, not to the installed skill directory.

| Purpose | Repository path |
|---|---|
| Repository instructions | `AGENTS.md` |
| Architecture and responsibilities | `architecture/overview.md` |
| Handoff | `protocols/handoff.md` |
| Taskbook requirements | `protocols/taskbook.md` |
| Experiment records | `protocols/experiment.md` |
| Independent review | `protocols/review.md` |
| Change control | `protocols/change-control.md` |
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
7. DSH executes without silently changing scientific semantics.
8. Analyze the returned evidence independently; use `protocols/review.md` under `PROTOCOL_ROOT`.
9. Decide accept, revise, run more experiments or reject.
10. Record material changes using `protocols/change-control.md` under `PROTOCOL_ROOT`.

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
Read the relevant repository protocol and template for the current task. Load `AGENTS.md` from the verified `PROTOCOL_ROOT`. Use the resource map above for all protocol and template reads.
