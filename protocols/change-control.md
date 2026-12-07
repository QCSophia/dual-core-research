# Change Control Protocol

## Changes that require approval
Any change to research question, hypothesis, scientific model, mathematical definition, dataset, inclusion/exclusion rule, preprocessing, metric, sampling method, experimental condition, statistical method or acceptance criterion.

## Engineering changes that may proceed with disclosure
Refactoring, parallelization, memory optimization, compiler flags, implementation substitutions or performance tuning may proceed only when scientific semantics and outputs remain equivalent. Validate equivalence against a reference implementation or test suite where feasible.

## Change request fields
- Change ID and date
- Taskbook/version affected
- Proposed change and reason
- Scientific versus engineering classification
- Expected impact on validity, comparability and reproducibility
- Validation plan and rollback plan
- Decision, approver and date

If uncertain whether a change affects scientific meaning, treat it as scientific and request approval. Never overwrite prior results; create a new run/version.
