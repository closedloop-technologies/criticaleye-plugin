# Evaluation Model

Use this model whenever CriticalEye compares reality with a Success Criterion,
Metric, or Hypothesis.

## Provenance chain

```text
retrievable Evidence -> time-bound Observation -> Evaluation -> optional Finding
  -> explicit Decision
```

- **Evidence** is a retrievable source. Preserve its URI, source type, capture
  time, method, population, time window, and content hash when available.
- **Observation** is a time-bound statement or measurement about reality. Name
  its method, population, time window, Metric scale, Goal Version or Milestone
  lineage, and supporting Evidence URIs.
- **Evaluation** names its target and method, then compares Observations with a
  Success Criterion, Metric, or Hypothesis.
- **Finding** is an evidence-backed discrepancy, uncertainty, risk, or
  opportunity requiring consideration. It remains open until an authorized
  actor makes a separate Decision.

## Results and execution

Use only target-appropriate results:

| Target                      | Results                                     |
| --------------------------- | ------------------------------------------- |
| Success Criterion or Metric | `met`, `not_met`, `unresolved`              |
| Hypothesis                  | `supported`, `contradicted`, `inconclusive` |

Record execution separately as `planned`, `succeeded`, or `failed`. A failed
query, unavailable provider, timeout, refusal, or missing permission has no
Evaluation result. Preserve the execution error and gather or repair Evidence.

Missing or conflicting Evidence produces `unresolved` or `inconclusive`, often
with an uncertainty Finding. It never becomes `not_met` or `contradicted`
merely because measurement failed.

## Compatibility

Read legacy records without rewriting their history. Normalize only when a
consumer needs the canonical meaning:

| Legacy value                       | Canonical interpretation                                           |
| ---------------------------------- | ------------------------------------------------------------------ |
| `pass`, `met`, `verified`, `MATCH` | Successful comparison hint: `met` or `supported`, based on target  |
| `fail`, `failed`, `MISMATCH`       | Successful comparison hint: `not_met` or `contradicted`            |
| `warn`, `symptom`                  | `unresolved` or `inconclusive`; create no Issue automatically      |
| `cant`, `unmeasurable`, timeout    | Execution failure; no Evaluation result                            |
| `wont`, refusal                    | Execution refusal; no Evaluation result                            |
| `unverified`                       | No supported conclusion; inspect execution and Evidence separately |

Legacy hints in a planned run record are not results until execution and
comparison succeed. Serialized migrations should add a schema version and
canonical fields while retaining the legacy value during the compatibility
window.

## Output boundary

An evaluator may return Observations, an Evaluation, and Findings. It may not
silently revise a Goal or Plan, classify a Finding as corrective work, or make
the Goal Owner's Decision. Keep prompts, secrets, credentials, and unnecessary
personal data out of Evidence summaries.

Local `scripts/check.py` adapters and the hosted paid evaluator use the same
`2.0` review envelope: `summary`, `evaluation`, `observations`, and `findings`.
Every returned Observation and Finding cites at least one supplied Evidence URI.
Persisted records add stable IDs and Goal Version or Milestone lineage. A local
process writes `evaluation.json` during its invocation; exit success without a
fresh, valid envelope is successful execution with a pending Evaluation.
