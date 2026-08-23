---
name: goal-to-plan
description: Convert goal.md into a milestone-driven plan.md with a Kanban-style DAG, critical path, validation plan, and active milestone.
---

# Goal-to-Plan Skill

## Purpose

Convert `goal.md` into `plan.md`: a milestone-driven execution plan represented as a Kanban-style directed acyclic graph.

## Inputs

- `goal.md`
- Existing goal state
- Known constraints and risks
- Existing Goal-shaping Artifacts and Decisions

## Outputs

- `plan.md`
- Milestone definitions
- DAG nodes and edges
- Critical path
- Risk-first execution order
- Active milestone recommendation
- Plan evaluation report

## Procedure

1. Read `goal.md` completely before planning.
2. Extract outcomes, success criteria, risks, constraints, and non-goals.
3. Identify the smallest usable end-to-end product slices.
4. Turn those slices into milestones.
5. Decompose each milestone into build, artifact, research, review, and validation nodes.
6. Add dependency edges only when a real ordering constraint exists.
7. Identify the critical path.
8. Identify the most material uncertainty in each milestone and create the
   smallest artifact, research, prototype, or validation step that can resolve
   it before broad implementation expands.
9. Reorder early work toward risk reduction and learning. Do not put a large
   implementation step ahead of a cheaper, reversible way to test its premise.
10. Emit `plan.md` with both human-readable and agent-readable structure.
11. Run [plan-evaluation](../plan-evaluation/SKILL.md) before accepting the
    plan. Correct mandatory gate failures and material rubric gaps, then
    preserve the evaluation report with the plan evidence.

## Milestones Versus Steps

A milestone is a vertical, outcome-bearing slice: a user or agent can do
something useful end to end, and evidence can show whether it worked. A
milestone is not a project phase, team boundary, engineering layer, or a list
of tasks.

A step is the bounded work needed to reach or validate a milestone. In
`plan.md`, steps are build, artifact, research, review, or validation nodes.
In the execution system, steps become tickets. Steps may be technical and need
not independently deliver user value; the milestone they support must.

Use this rule when decomposing work:

- A milestone answers: “What new usable capability is delivered, and what
  separate Evaluation will test its intended contribution?”
- A step answers: “What is the smallest next action that moves us toward or
  de-risks that outcome?”
- If a proposed milestone is “build backend,” “add UI,” “write tests,” or
  similar, convert it into steps within a vertical milestone.

## Learning Before Expansion

For every material uncertainty, prefer an early step that produces evidence
over a broad implementation step that assumes success. Appropriate early
learning steps include a prototype, comparison artifact, user review,
integration spike, data sample, feasibility test, or focused validation run.

Record the question, expected evidence, decision it unlocks, and stop
condition. Expand implementation only after the evidence supports the chosen
direction or a human explicitly accepts the remaining risk.

## Planning principles

- Prefer half of a baked cake over a half-baked cake.
- Move risky assumptions as early as possible.
- Keep every milestone user-visible or agent-observable.
- Avoid plans that only mirror engineering layers.
- Every uncertain milestone needs validation hypotheses.
- Represent work (`planned`, `active`, `blocked`), Delivery (`not_delivered`,
  `delivered`), and Validation (`unevaluated`, `validated`, `contradicted`,
  `unresolved`, `not_sustained`) independently.
- Never infer Validation from closed tickets or Delivery. A non-unevaluated
  Validation state must cite a named Evaluation and retrievable Evidence.

## Quality bar

A valid plan must let an agent answer:

- What is the active milestone?
- What is the next unblocked work?
- Why does this work matter?
- What depends on it?
- How will the milestone be validated?

Use [plan-evaluation](../plan-evaluation/SKILL.md) for the independent
evidence-based acceptance review. This quality bar is a planning aid, not a
substitute for the evaluation rubric.
