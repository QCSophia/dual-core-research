# Experiment Protocol

1. Freeze and identify source data; preserve an untouched raw copy.
2. Record code revision, dependencies, runtime environment and hardware.
3. Record all parameters, random seeds, sampling rules and commands.
4. Define baseline/control runs before interpreting outcomes.
5. Run pilot tests to validate instrumentation and data pipeline; do not conflate pilot and confirmatory results.
6. Preserve failed, partial and anomalous runs with logs and reasons.
7. Keep raw observations separate from cleaned/derived data.
8. Document every transformation and its parameters.
9. Report uncertainty, variability, sample size and exclusions.
10. Re-run a subset independently where feasible.
11. Generate figures from traceable data and retain plotting scripts.
12. Do not tune analysis choices solely to obtain a desired result; disclose exploratory analyses.

Minimum run record: run ID, timestamp, taskbook version, code revision, data ID/checksum, environment, command, parameters, seed, exit status, log path and output paths.
