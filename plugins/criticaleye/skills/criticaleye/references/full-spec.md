# CriticalEye Full Specification

This document is the repo-local specification for the goals and semantics of CriticalEye.

## 1. Scope

CriticalEye is a Goal-to-reality alignment system. Its job is to preserve an
approved desired reality, plan usable Milestones, compare reality with named
Success Criteria, Metrics, and Milestone Hypotheses, and route decided Findings
into disciplined improvement.

In practical terms, CriticalEye turns:

- intent into versioned Goals and binary Success Criteria
- Goals into Plans, usable Milestones, and Milestone-scoped Hypotheses
- retrievable sources into Evidence, Observations, and Evaluations
- decided Findings into Issue or Inefficiency workflows

The repository therefore serves three roles at once:

1. Canonical Goal state under `goal-state/`
2. An operator interface via the `ce` CLI
3. A specification and prototype that can integrate with a separate agent runner

## 2. Normative source order

Use these sources in this order when implementing or reviewing behavior:

1. [AGENTS.md](../../../../AGENTS.md) is the canonical local contract for record lifecycle,
   agent responsibilities, and reproducibility.
2. [README.md](../../../../README.md), [CLI.md](../../../../CLI.md),
   [datamodel.md](../../../../datamodel.md), [workflows.md](../../../../workflows.md), and
   [docs/METHODOLOGY.md](../../../../docs/METHODOLOGY.md) define the product framing, operator
   workflow, and triage semantics.
3. [goal.md](../../../../goal.md), [plan.md](../../../../plan.md), and `goal-state/` provide the
   current file-backed Goal, Plan, Milestone, and Evidence examples.

Important conflict resolution:

- The canonical triage direction is strict run-backed promotion into GitHub Issues and PRs, as described
  in `CLI.md`, `workflows.md`, and `docs/METHODOLOGY.md`.

## 3. Product goals

CriticalEye exists to make goals operational and falsifiable.

### 3.1 Primary goals

- Define desired reality in a Goal Version with Success Criteria and Metrics.
- Use Milestone Hypotheses to expose uncertainty in the Plan.
- Let agents choose or adapt Evaluation methods at run time.
- Preserve measurement knowledge, not just measurement outputs.
- Emit durable Evidence, Observations, Evaluations, and Findings instead of
  transient intuition.
- Route failures into a medical-style triage loop that can converge on treatment.
- Keep the measurement system self-aware enough to detect when it cannot measure reality.
- Separate business or life truth from operational observability truth.

### 3.2 Architectural goals

- Keep workflow policy in-repo and versioned.
- Support multiple domains: business, personal, and system health.
- Support a control-plane repo that can observe one or more application or subject repos.
- Enable sandboxed planning, coding, execution, verification, and environment introspection.
- Support a future autonomous coding agent and chatbot that can work across repos and GitHub
  Issues and PRs.
- Manage the cost of observability in tokens, compute, external data calls, and human review time.

### 3.3 Product philosophy

- Evidence first, dashboards second
- Read-only by default
- Reproducible and append-only where it matters
- Explicit provenance between observation and action
- Agents learn over time by updating facts and checks

## 4. Non-goals

CriticalEye is not intended to be:

- a passive dashboard product whose main output is charts
- a system that creates symptoms without a measurement record
- a license to mutate source systems directly during checking
- a place where exploratory scripts become canonical truth without corroboration
- a long-term store for every raw log or trace
- a scheduler, workspace manager, retry loop, or coding-agent runner

## 5. Plane model

CriticalEye has several interacting planes.

### 5.1 Control plane

The control plane is the Goal Version, Plan, domain records, and agent-readable
workflow in this repository.

It is responsible for:

- defining Goals, Success Criteria, Metrics, Milestones, and Hypotheses
- storing Evaluation methods, Facts, and run history
- preserving evidence pointers and reproducibility data
- defining how agents should interpret outcomes
- deciding what should be escalated into triage

### 5.2 Subject or application plane

The subject plane is the system being improved. It can be:

- an application repository
- a business system
- a personal operations stack
- a combination of code, data services, docs, and external tools

The subject plane is responsible for the underlying reality being measured. Treatments usually land
there.

### 5.3 Data plane

The data plane contains the raw and normalized facts needed for evaluation:

- connectors and fetched raw data
- transforms into canonical forms
- metric recipes and ensembles

### 5.4 Meta-observability plane

The measurement system should observe itself through traces, metrics, and logs so operators can
understand cost, timing, data quality, and blind spots.

### 5.5 Publishing plane

The publishing plane converts Evidence into workflow records:

- symptom issues
- diagnosis issues
- treatment PRs

## 6. Core domain model

### 6.1 Goal and Goal Version

The local root is a Goal. `goal-state/goal.json` is its current Goal Version,
preserved versions live under `goal-state/goal-versions/`, and the Plan names
the exact `goal_version_id` it pursues.

### 6.2 Success Criterion, Milestone, and Hypothesis

A Success Criterion is a binary assertion governing Goal Achievement and lives
under `goal-state/success-criteria/<criterion-id>/`. A Milestone is a usable
outcome. A Hypothesis is a falsifiable Milestone prediction linking that
outcome to Goal Success Criteria or Metrics; it lives under
`goal-state/hypotheses/` and is never the root.

Milestone progress is three independent values: work (`planned`, `active`, or
`blocked`), Delivery (`not_delivered` or `delivered`), and Validation
(`unevaluated`, `validated`, `contradicted`, `unresolved`, or
`not_sustained`). Every non-unevaluated Validation cites a named Evaluation and
retrievable Evidence. Legacy `complete` and `validating` records are delivered
but unevaluated; the original value remains migration provenance.

### 6.3 Two product skill boundaries

CriticalEye uses Agent Skills at two boundaries:

1. Goal Owner Skills under `plugins/criticaleye/skills/*`
   - These are product capabilities shipped in the Codex plugin.
2. Operator Skills under `.agents/skills/*`
   - These are repository-local capabilities for working on CriticalEye.

Agents must not confuse Goal Owner product capabilities with Operator runbooks.
Success Criterion records are domain state, not Agent Skills.

### 6.4 Success Criterion knowledge

#### `criterion.json`

Defines the assertion, stable ID, exact Goal Version, optional Metric links, and
Evaluation timing.

#### `CHECKS.md`

Purpose:

- preserve procedural knowledge
- record recipes that have worked
- document caveats, preferred checks, and checks to avoid

Role:

- evolving cookbook for how to evaluate the Success Criterion

#### `FACTS.md`

Purpose:

- preserve append-only stylized truths about the environment and the data

Required shape for durable facts:

- Fact title
- Evidence
- Interpretation
- Implication

Role:

- contextual memory used to avoid repeating measurement mistakes

#### `RUNS.md`

Purpose:

- append-only ledger of check executions and Evaluation results

Typical fields:

- timestamp
- check name or identifier
- execution status and separate Evaluation result
- summary
- stats such as duration, tokens, or cost when available
- evidence pointer

Role:

- official historical record of what was concluded and why

#### `scripts/`

Purpose:

- exploratory or reference implementations of checks

Role:

- executable muscle, but not the canonical source of meaning

### 6.5 Evaluation evidence records

Each run should produce a durable record such as `run-<timestamp>.md` and cite
retrievable Evidence rather than treating the record itself as proof.

Evidence packs should contain or point to:

- the check or script used
- relevant inputs and query windows
- outputs or summaries of those outputs
- hashes, identifiers, or pointers needed for reproduction
- token and cost data when available

## 7. Agent operating contract

Agents working inside CriticalEye are expected to follow this loop:

1. Load the Goal Version, Plan, active Milestone, named Success Criterion or
   Hypothesis, and relevant method/history files.
2. Synthesize a plan using those files.
3. Execute measurement using code, scripts, or remote systems as needed.
4. Analyze results using robust comparisons and contextual reasoning.
5. Record time-bound Observations with retrievable Evidence.
6. Compare them with the named target in an Evaluation.
7. Preserve any Finding without implying a Decision.
8. Update durable knowledge if new truths or better procedures were learned.
9. Persist execution, Evaluation, and Evidence links.
10. Ask the authorized actor to decide whether a Finding warrants triage.

Minimum required reads before acting:

- `goal-state/goal.json` and the exact preserved Goal Version
- `goal-state/plan.json` and active Milestone
- Success Criterion `criterion.json`, `CHECKS.md`, `FACTS.md`, and `RUNS.md`
  when evaluating Goal success
- Milestone-scoped Hypothesis when evaluating its prediction

Agents must not:

- treat scripts as canonical without corroboration
- write ephemeral observations into durable knowledge as if they were stable truths
- mutate unrelated source files without an intentional treatment path
- bypass the Evidence -> Observation -> Evaluation -> Finding -> Decision trail
  when escalating corrective work

## 8. Measurement loop

CriticalEye's core loop is:

1. Select one Goal Success Criterion, Metric, or Milestone Hypothesis
2. Read local knowledge
3. Plan the current best check strategy
4. Execute or adapt code
5. Collect and normalize data
6. Record Observations with Evidence links
7. Evaluate the named Success Criterion, Metric, or Hypothesis
8. Keep execution failure separate from the Evaluation result
9. Append facts or improve checks if warranted
10. Preserve any Finding and obtain a separate Decision before triage

This is a learning loop, not just a polling loop. The repository should get better at measuring
reality over time.

## 9. Evaluation taxonomy

Use the canonical definitions and compatibility table in
[evaluation-model.md](evaluation-model.md). A Success Criterion or Metric is
`met`, `not_met`, or `unresolved`. A Hypothesis is `supported`,
`contradicted`, or `inconclusive`.

Execution is independently `planned`, `succeeded`, or `failed`. Missing
permissions, provider failure, timeouts, and refusals record no Evaluation
result. Legacy pass, fail, warning, symptom, verified, and unverified values
remain readable as compatibility hints; they are never silently rewritten into
historical conclusions.

## 10. Triage model

CriticalEye reaches the medical workflow only after canonical evaluation:

- Evidence -> Observation -> Evaluation -> Finding -> Decision
- Issue Decision -> Symptom -> Diagnosis -> Treatment -> Resolution

### 10.1 Symptom

A Symptom is the evidence-backed manifestation of an Issue after a Finding has
been classified for corrective work.

It is not:

- automatically a bug report
- automatically a feature request

It is:

- a structured signal that the hypothesis may be false

Symptoms should be created only from a Finding, its Evaluation, and linked
Evidence. Evaluators create no provider issue automatically.

### 10.2 Diagnosis

A diagnosis is a falsifiable explanation for one or more symptoms.

It should:

- link to symptoms
- state a testable theory
- define how confirmation or refutation will occur

### 10.3 Treatment

A treatment is the implementation of the fix for a confirmed diagnosis, usually as a PR.

It should:

- link back to the diagnosis
- be re-evaluated after deployment or merge when new Evidence is available

### 10.4 Alternative symptom outcomes

Not every symptom becomes a treatment.

- False positive
  - the measurement or interpretation was wrong
- Resolved
  - the problem disappeared or was resolved indirectly

Rejections should feed back into `FACTS.md` or `CHECKS.md` so the system learns
without changing the Success Criterion's meaning.

## 11. Strict provenance rules

CriticalEye is explicit about provenance.

- A run preserves immutable execution details and Evidence pointers.
- Triage promotion should preserve a link back to that run.
- The control plane retains the evidence history even when work happens elsewhere.
- The subject plane receives symptoms, diagnoses, and treatments when a `target_repo` is defined.

This means a conclusion is reconstructible from Evidence, Observations, the
Evaluation method and target, and the run record—not from a later retelling.

## 12. Knowledge maintenance rules

### 12.1 What belongs in `criterion.json`

- stable Success Criterion ID and statement
- exact Goal Version lineage
- linked Metrics
- Evaluation timing

### 12.2 What belongs in `CHECKS.md`

- recipes that worked
- recipes that failed in instructive ways
- preferred sources at different scales
- caveats and heuristics for future agents

### 12.3 What belongs in `FACTS.md`

- interpreted truths that remain useful across runs
- external quirks such as maintenance windows, rate limits, and data lags
- context that changes how future measurements should be read

### 12.4 What belongs in `RUNS.md`

- one run at a time
- timestamped execution states and Evaluation results
- concise summaries
- evidence pointers
- execution stats when available

### 12.5 What does not belong in durable knowledge

- raw chain-of-thought
- speculative conclusions with no evidence
- temporary debugging noise
- duplicated content already preserved in a better record

## 13. Reproducibility and cost accounting

Every durable conclusion should be reproducible from:

- the Goal Version, Success Criterion or Milestone Hypothesis
- the code or scripts used
- the evidence pack or linked raw data
- run metadata such as timestamps, windows, and identifiers

Cost matters. A conforming implementation should try to manage:

- token usage
- external API calls
- compute time
- human review burden

When available, checks may report usage via code such as:

```python
from criticaleye.utils import write_run_stats

write_run_stats(tokens=500, cost=0.002)
```

## 14. Observability of the observability system

CriticalEye should instrument itself.

Recommended spans include:

- `job.run`
- `connector.fetch`
- `connector.write_raw`
- `transform.normalize`
- `transform.derive`
- `check.execute`
- `detector.run`
- `evidence.pack`
- `publish.github_issue`

Recommended metrics include:

- `etl_records_fetched_total{source,object}`
- `etl_records_written_total{source,object}`
- `etl_cursor_lag_seconds{source,object}`
- `check_runs_total{check_id,execution_status}`
- `evaluations_total{target_type,result}`
- `anomalies_detected_total{metric}`
- `dq_missing_rate{table,column}`
- `dq_duplicate_rate{table}`

Storage guidance:

- warehouse truth can be SQLite in dev and Postgres in prod
- raw snapshots may be short-lived if run records persist
- OTEL traces and logs can be short retention
- long-lived value should center on run records, baselines, annotations, and evidence

## 15. Operator workflow

The CLI contract organizes work into these areas:

- `ce goal` and `ce plan`
  - initialize, inspect, version, plan, or migrate a Goal
- `ce criterion`
  - list or add Success Criteria
- `ce run`
  - execute evaluators, inspect history, and inspect logs
- `ce triage`
  - promote, reject, map, and inspect symptoms/diagnoses/treatments
- `ce skills`
  - list and validate skills
- `ce doctor`
  - validate repository integrity
- `ce config`
  - show and change configuration

Hidden `ce hyp` and `ce expect` commands exist only for legacy
discovery/migration. The old `ce ux` root-Hypothesis dashboard was removed.
SpecLoop is experimental, consumes canonical Goal state, and is not a supported
service boundary.

Operationally, the main loops are:

1. Shape and approve a Goal Version with Success Criteria.
2. Plan usable Milestones and Milestone-scoped Hypotheses.
3. Run evaluators and record execution separately from Evaluation results.
4. Preserve Findings and obtain a Decision before triage.
5. Improve methods when execution fails or Evidence is missing.

## 16. Relationship to orchestration

CriticalEye can be paired with a separately installed orchestration system, but that system is
optional and not part of this core collection.

CriticalEye defines:

- what the system is trying to prove
- which records hold long-lived knowledge
- how Observations, Evaluation results, Findings, and Decisions should be interpreted
- how triage should work

An orchestration system may define:

- how a long-running service loads workflow policy
- how workspaces are managed safely
- how issue polling, retries, and reconciliation behave
- how coding-agent sessions are launched and observed

In short:

- CriticalEye is the domain and evidence contract.
- An optional orchestration system is the runner contract.

Do not add runner behavior to this core specification.

## 17. Current roadmap and target state

The repo's roadmap points toward:

- a chatbot that can work across the control repo and application repos
- a CriticalEye coding agent that can inspect repos, run checks, and manage GitHub triage
- sandboxed execution with planning, coding, execution, and verification steps
- better cost and efficiency controls for Evidence collection and Evaluation
- alignment with modern agentic system patterns such as Devin-like or OpenHands-like workflows

These are target-state goals. They should be implemented in a way that preserves the core contracts
above rather than replacing them.

## 18. Conformance checklist

A change is aligned with CriticalEye when it preserves these properties:

- Goals are versioned alignments with desired reality.
- Success Criteria are first-class Goal Version-scoped records.
- Hypotheses have one meaning: falsifiable Milestone predictions.
- Milestone Delivery never implies Validation, and Validation always cites an
  Evaluation and Evidence.
- Goal Achievement depends on required Goal Success Criteria and the Goal
  Owner's acceptance Decision, not tickets or Milestone state.
- Agents read the relevant local knowledge before acting.
- Durable truths are separated from ephemeral execution details.
- Every triaged Symptom can be traced to a Finding, Evaluation, Observation,
  and retrievable Evidence.
- Failed executions feed back into observability without becoming domain
  Evaluation results.
- Orchestration details remain outside this core specification and may be supplied by an optional
  extension.
- The system stays read-only by default with explicit, reviewable treatment paths for mutations.
