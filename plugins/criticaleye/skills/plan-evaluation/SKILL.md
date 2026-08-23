---
name: plan-evaluation
description: Evaluate Goal-to-Plan documents with an evidence-based 100-point rubric for alignment, milestones, dependencies, risk, validation, tickets, scope, and active-milestone readiness.
---

# Plan Evaluation

## Purpose

Determine whether a plan is ready to guide execution without relying on the
original conversation. This skill evaluates the Plan document and its linked
goal state; it does not merely check whether the document exists. This readiness
review is not a domain Evaluation of reality and does not produce Goal
Achievement evidence.

## When To Use

Use after creating or materially revising `plan.md`, before accepting a plan,
before moving to a new active milestone, or when delivery has stalled because
the next action is unclear. Read the goal, plan, milestone definitions,
hypotheses, observations, and active tickets before scoring.

## Inputs

- `goal.md` and, when available, `goal-state/goal.json`
- `plan.md` and, when available, `goal-state/plan.json`
- Milestone definitions and their entry and exit criteria
- Active hypotheses, observations, and tickets
- Existing Decisions, constraints, and Evidence records

## Evaluation Rules

- Score Evidence in the records and documents, not the author’s intent.
- Cite the file path, heading, ID, or command output for every score.
- Treat an intentionally deferred item as a boundary only when the plan says
  when and why it is deferred.
- Award partial credit only for concrete, usable evidence.
- Give one smallest actionable improvement for each category below full score.
- Do not accept a plan that fails a mandatory gate, regardless of its total.

## Rubric

| Category                                     | Points | Full-credit standard                                                                                                                                                            |
| -------------------------------------------- | -----: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Goal alignment and boundaries                |     15 | Every milestone traces to a desired outcome or success criterion, respects non-goals, and makes material tradeoffs explicit.                                                    |
| Usable milestone slices                      |     15 | Each milestone produces a user-visible or agent-observable end-to-end capability, rather than an engineering layer.                                                             |
| Dependencies and critical path               |     10 | DAG edges reflect genuine ordering constraints, no avoidable cycles or hidden prerequisites exist, and the critical path is credible.                                           |
| Risk-first sequencing and feasibility        |     10 | High-risk assumptions have bounded learning steps before broad implementation, scope fits available constraints, and irreversible or expensive work is delayed until justified. |
| Entry, exit, and acceptance criteria         |     15 | Each milestone has explicit entry criteria and independently observable, testable exit evidence.                                                                                |
| Hypotheses and validation coverage           |     15 | Uncertain claims have falsifiable hypotheses, observation methods, pass/fail conditions, and linked validation work.                                                            |
| Ticket traceability and completeness         |     10 | Active tickets link to goal, milestone, and relevant hypotheses; they have dependencies and verifiable acceptance criteria without duplication.                                 |
| Assumptions, decisions, and unresolved risks |      5 | Confirmed facts, assumptions, defaults, decisions, open questions, and risk owners are distinguishable.                                                                         |
| Active-milestone readiness                   |      5 | One active milestone has unblocked next work, needed inputs, validation work, and a clear reason it is the best next slice.                                                     |

## Mandatory Gates

The plan is not ready when any of the following is true:

- The goal, plan, or active milestone cannot be identified.
- A milestone is only an implementation layer such as “build backend” or
  “add tests,” with no end-to-end outcome.
- An active milestone has no observable exit evidence or no validation path for
  its material uncertainty.
- Broad implementation is scheduled ahead of a cheaper, reversible learning
  step for a known material uncertainty.
- The plan depends on an unstated external decision, resource, or prerequisite.
- Tickets advance an unrelated milestone, lack acceptance criteria, or cannot
  be traced back to the goal.
- Known sensitive, safety, cost, or irreversible-action risks lack the required
  approval or review boundary.

## Procedure

1. Verify that the required Goal, Plan, Milestone, and Ticket records exist.
   Record missing records as mandatory-gate failures where applicable.
2. Build a traceability map from each goal success criterion to milestones,
   hypotheses, validation tickets, and expected evidence.
3. Inspect every milestone for a usable outcome, real dependencies, entry
   criteria, exit criteria, and a bounded scope.
4. Inspect the DAG for unnecessary edges, hidden prerequisites, disconnected
   work, broad implementation ahead of needed learning steps, and a critical
   path that conflicts with the stated risk order.
5. Inspect hypotheses and tickets for measurable pass/fail conditions,
   evidence methods, duplication, and active-milestone focus.
6. Score every rubric category, cite evidence, and identify the smallest repair
   for every lost point.
7. Decide readiness using both the total score and mandatory gates. Do not
   infer approval from a high score alone.
8. Preserve the report beside the Plan, in the relevant review record, or in
   the change request that proposes plan acceptance.

## Decision Thresholds

- `90-100` with no mandatory gate failures: ready to accept and execute.
- `75-89` with no mandatory gate failures: usable after targeted revisions are
  recorded and accepted.
- `60-74`: revise and re-evaluate before execution expands.
- `0-59` or any mandatory gate failure: not ready; repair the plan before
  creating or advancing execution work.

## Report Format

```markdown
# Plan Evaluation: <plan-id or title>

Records and documents reviewed:

- goal.md: ...
- plan.md: ...
- goal state: ...

Mandatory gate failures:

- none | ...

| Category                                     | Score | Evidence | Improvement |
| -------------------------------------------- | ----: | -------- | ----------- |
| Goal alignment and boundaries                |   /15 | ...      | ...         |
| Usable milestone slices                      |   /15 | ...      | ...         |
| Dependencies and critical path               |   /10 | ...      | ...         |
| Risk-first sequencing and feasibility        |   /10 | ...      | ...         |
| Entry, exit, and acceptance criteria         |   /15 | ...      | ...         |
| Hypotheses and validation coverage           |   /15 | ...      | ...         |
| Ticket traceability and completeness         |   /10 | ...      | ...         |
| Assumptions, decisions, and unresolved risks |    /5 | ...      | ...         |
| Active-milestone readiness                   |    /5 | ...      | ...         |

Total: /100
Decision: ready | targeted revision | revise and re-evaluate | not ready
First corrective action: ...
```

## Failure Modes

Avoid treating a polished Gantt chart or a populated ticket board as a valid
plan, rewarding generic exit criteria, inferring validation from task
completion, or allowing a future milestone to hide an unresolved active risk.
