---
name: criticaleye
description: Lead CriticalEye's evidence-driven workflow from goal definition through vertical plans, milestone evidence, work items, and provider-neutral issue tracking. Use when a user needs to create, run, assess, or improve that workflow.
---

# CriticalEye

Use this as the main skill for CriticalEye work. It chooses the right sibling
skill, preserves the handoff between stages, and keeps the workflow anchored to
evidence instead of task completion.

This skill works with the sibling CriticalEye skills in this collection. Read
`references/full-spec.md` only when implementing CriticalEye itself.

## Core Concepts

| Concept       | Definition                                                                                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Goal          | A durable statement of the outcome, boundaries, success evidence, and non-goals.                                                                                         |
| Plan          | A dependency-aware route from the Goal Version to usable Milestones. It is not a task list.                                                                              |
| Milestone     | A usable vertical slice: an end-to-end outcome with entry criteria, exit evidence, and dependencies.                                                                     |
| Hypothesis    | A falsifiable Milestone prediction connecting its usable outcome to Goal Success Criteria or Metrics.                                                                    |
| Observation   | A time-bound statement or measurement about reality.                                                                                                                     |
| Evidence      | A retrievable source that supports an Observation.                                                                                                                       |
| Evaluation    | A comparison of Observations and Evidence with a Success Criterion, Metric, or Hypothesis.                                                                               |
| Finding       | An evidence-backed discrepancy, uncertainty, risk, or opportunity requiring consideration; it is not a Decision.                                                         |
| Work item     | A bounded build, research, validation, artifact, or observation action that advances one milestone.                                                                      |
| Issue         | Evidence that an expected outcome failed. It follows symptom, diagnosis, treatment, and verified-resolution workflow.                                                    |
| Inefficiency  | Evidence that an outcome succeeded at avoidable or unacceptable cost. It follows baseline, optimization hypothesis, bounded experiment, and adopt/defer/reject workflow. |
| Issue tracker | A destination adapter. It maps canonical CriticalEye fields and transitions to a provider without changing their meaning.                                                |

## Workflow

Use the first applicable stage. Do not skip directly from an ambiguous request to
tickets, and do not mark a milestone healthy because its tasks are complete.

| Stage                         | Use this skill                                                         | Produce before continuing                                                              |
| ----------------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Clarify an ambiguous outcome  | [goal-interviewing](../goal-interviewing/SKILL.md)                     | Confirmed facts, assumptions, constraints, success evidence, and open questions.       |
| Record the agreed goal        | [goal-setting](../goal-setting/SKILL.md)                               | `goal.md` with success criteria, risks, constraints, and non-goals.                    |
| Compare meaningful directions | [artifact-heavy-goal-setting](../artifact-heavy-goal-setting/SKILL.md) | A decision artifact that makes tradeoffs and risks inspectable.                        |
| Turn the goal into milestones | [goal-to-plan](../goal-to-plan/SKILL.md)                               | `plan.md` with a dependency DAG, critical path, validation plan, and active milestone. |
| Make a milestone usable       | [milestone-optimization](../milestone-optimization/SKILL.md)           | A vertical slice with explicit entry criteria, exit evidence, and learning steps.      |
| Check plan readiness          | [plan-evaluation](../plan-evaluation/SKILL.md)                         | A scored review and the smallest changes needed before execution.                      |
| Evaluate Milestone truth      | [hypothesis-generation](../hypothesis-generation/SKILL.md)             | Falsifiable Hypotheses, Observation methods, and pass/fail Evidence.                   |
| Advance the active milestone  | [ticket-generation](../ticket-generation/SKILL.md)                     | Traceable work items with owner, dependency, and validation evidence.                  |
| Classify a finding            | [issue-taxonomy](../issue-taxonomy/SKILL.md)                           | A canonical class: issue or inefficiency, with preserved evidence and baseline.        |
| Route tracked work            | [issue-tracker](../issue-tracker/SKILL.md)                             | A provider-neutral record mapped to the configured tracker destination.                |

The normal loop is:

```text
goal -> plan -> active milestone -> hypothesis
  -> evidence -> observation -> evaluation -> optional finding
  -> Goal Owner decision -> continue, revise, or classify corrective work
```

## Operating Rules

1. Start with the user request and existing local records and documents. Ask only for facts
   that cannot be learned from the repository or supplied evidence.
2. Keep one active milestone. Defer work that does not create, de-risk, or
   validate that milestone.
3. Put learning and risk-reduction steps before broad implementation. A vertical
   slice should prove an end-to-end outcome as early as possible.
4. Keep execution status separate from Evaluation results. A failed check has
   no domain result; missing or conflicting Evidence is unresolved or
   inconclusive.
5. Track Milestone work, Delivery, and Validation independently. `delivered`
   means the usable capability exists; it remains `unevaluated` until a named
   Evaluation cites retrievable Evidence. Historical `complete` means delivered
   only and never implies validation.
6. Generate work items from the active milestone and its hypotheses. Every item
   must name the expected handoff or evidence it creates.
7. Preserve a Finding before asking an authorized actor for a Decision. If that
   Decision classifies corrective work:
   - An **issue** means the expected outcome failed. Preserve the symptom and
     evidence, diagnose the cause, apply a treatment, then verify resolution.
   - An **inefficiency** means the outcome succeeded with excessive cost. Record
     the baseline, test an optimization hypothesis, and decide whether to adopt,
     defer, or reject it.
8. Keep tracker semantics provider-neutral. Store the canonical class, state,
   evidence links, milestone, and hypothesis first; let the adapter choose labels,
   fields, and transitions for GitHub, Jira, Linear, or another destination.

## Stage Handoff

Before moving to the next stage, make the handoff inspectable without the
original conversation:

- Goal: outcome, scope, non-goals, success evidence, assumptions, and risks.
- Plan: milestones, dependencies, active milestone, validation, and critical path.
- Milestone: entry criteria, vertical-slice outcome, exit evidence, and learning needs.
- Hypothesis: claim, observation method, pass/fail condition, and evidence location.
- Work item: bounded action, dependency, expected evidence, and tracker destination.
- Finding: Evaluation link, kind, summary, Evidence, affected Goal Version or
  Plan, and open state. Record any Decision separately.

When comparing reality with a Success Criterion, Metric, or Hypothesis, read
[the Evaluation model](references/evaluation-model.md) and apply its provenance,
result, execution, and compatibility rules.

## Boundaries

- Keep checks and observations read-only by default. Require explicit approval
  for treatment changes, external writes, or irreversible tracker operations.
- Do not turn an issue into an inefficiency to avoid diagnosis, or an
  inefficiency into an issue without evidence of a failed expected outcome.
- Do not let the tracker redefine the workflow. The tracker is an adapter, not
  the source of truth for CriticalEye concepts.
- Do not add scheduling, workspace management, retries, or agent-runner
  behavior here; those are optional extensions outside the core workflow.

## Detailed Product Context

When changing CriticalEye's own CLI, data model, run logging, or medical-model
triage implementation, read [the full specification](references/full-spec.md)
and the repository's `AGENTS.md` before editing.
