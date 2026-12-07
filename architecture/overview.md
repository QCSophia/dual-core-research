# Architecture Overview

## Operating model
Dual-Core Research separates scientific decision-making from execution to reduce confirmation bias and improve traceability.

### Codex — Research & Intelligence Core
Owns:
- Research questions, scope, literature search/synthesis, evidence maps.
- Theory, mathematical reasoning, model selection, experimental design.
- Versioned taskbooks and acceptance criteria.
- Independent interpretation and review of DSH outputs.
- Decisions to accept, revise, extend, or reject a research direction.

Does not:
- Claim experiments ran unless execution evidence is supplied.
- Treat a proposed method as validated before testing.
- Authorize silent changes to scientific assumptions.

### DSH — Research & Execution Core
Owns:
- Feasibility checks and implementation planning.
- Code, local models, computational tools, orchestration and experiment execution.
- Raw outputs, logs, figures, derived datasets and reproducibility records.
- Reporting deviations, failures, resource limits and unexpected observations.

Does not:
- Silently redefine hypotheses, metrics, sampling rules, or acceptance criteria.
- Suppress failed runs or inconvenient results.
- Treat successful execution as proof of scientific validity.

## Shared source of truth
The project archive is authoritative for project-specific state. This repository is authoritative for workflow standards. Each handoff must identify project, taskbook version, source data/version, code revision, status and artifact locations.

## Decision rights
Engineering implementation details may be optimized by DSH if scientific semantics remain unchanged. Any change affecting scientific meaning requires a change request and Codex/user approval before it becomes the new approved plan.

## Independence
Codex's review should evaluate evidence and methods independently, without merely adopting DSH's conclusion. For high-risk claims, use a separate reviewer or independent computational check where feasible.
