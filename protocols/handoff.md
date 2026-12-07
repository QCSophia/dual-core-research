# Handoff Protocol

## Codex → DSH
Every execution handoff must include:
1. Project ID and task ID.
2. Taskbook ID, version, status and date.
3. Research question and objective.
4. Approved hypotheses and assumptions.
5. Method, algorithm and scientific definitions.
6. Inputs, data versions, exclusions and preprocessing.
7. Parameters, ranges, random seeds and environment requirements.
8. Controls, baselines, repetitions and acceptance criteria.
9. Expected outputs and required formats.
10. Known risks, stop conditions and escalation triggers.

DSH acknowledges receipt, checks feasibility and reports blockers before substantial execution. Ambiguities affecting scientific meaning must be resolved before proceeding.

## DSH → Codex
Return:
- Taskbook ID/version and implementation status.
- Code repository/revision and exact commands.
- Environment, dependencies and hardware details.
- Input identifiers/checksums and preprocessing.
- Parameters, seeds, repetitions and deviations.
- Raw output locations, logs, figures and derived-data lineage.
- Failed runs, warnings, resource limits and anomalies.
- Results summary clearly separated from interpretation.
- Reproduction instructions and unresolved questions.

## Handoff status
Use: `DRAFT`, `READY_FOR_REVIEW`, `APPROVED`, `IN_EXECUTION`, `BLOCKED`, `EXECUTED`, `UNDER_REVIEW`, `ACCEPTED`, `REJECTED`, `SUPERSEDED`.

Never infer approval from silence. Record who approved a scientific change and when.
