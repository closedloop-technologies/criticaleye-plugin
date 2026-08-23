---
name: milestone-optimization
description: Rework milestones into usable end-to-end slices with explicit entry criteria, exit criteria, dependencies, and validation needs.
---

# Milestone Optimization Skill

## Purpose

Ensure every milestone is a usable, validating slice of the end-to-end product rather than a partial implementation phase.

## Inputs

- Candidate milestones
- Goal success criteria
- Risks and assumptions
- Dependency graph
- Existing tickets and goal state

## Outputs

- Improved milestone list
- Active milestone recommendation
- Entry criteria
- Exit criteria
- User-visible outcomes
- Validation requirements

## Procedure

1. Reject milestones that only describe internal layers such as backend, frontend, infrastructure, or tests.
2. Reframe each milestone as something a user or agent can actually use.
3. Add entry criteria that describe what must already be true.
4. Add exit criteria that describe what evidence proves completion.
5. Move uncertain, risky, or assumption-heavy work earlier.
6. Split milestones that combine too many independent risks.
7. Merge milestones that do not create standalone usable value.
8. Assign an active milestone based on risk, dependency order, and product value.
9. For each material uncertainty, add the smallest learning step that can
   produce evidence before broad implementation begins.

## Learning-First Rule

Do not schedule broad implementation as the first response to an untested
assumption. Start with a bounded artifact, research task, prototype,
integration spike, user review, data sample, or validation run when it can
materially change the decision.

Each learning step must state:

- the question or assumption being tested,
- the evidence it will produce,
- the decision the evidence unlocks,
- and the stop condition that prevents open-ended exploration.

Learning steps are not milestones by themselves unless they leave a user or
agent with a usable capability that can be evaluated. They are steps within a milestone
or prerequisites for selecting the next vertical milestone.

## Milestone quality checklist

A milestone is valid when:

- it has a user-visible or agent-visible outcome,
- it can be tested independently,
- it produces evidence,
- it advances the end-to-end workflow,
- it is small enough to complete without hiding risk,
- and it has explicit hypotheses for uncertain claims.

Record three independent progress dimensions:

- work status: `planned`, `active`, or `blocked`;
- Delivery: `not_delivered` or `delivered`;
- Validation: `unevaluated`, `validated`, `contradicted`, `unresolved`, or
  `not_sustained`, with a cited Evaluation and Evidence for every state except
  `unevaluated`.

Treat legacy `complete` as delivered but unevaluated. Never use ticket closure
or Delivery as evidence of Validation.

## Anti-patterns

Avoid milestones named:

- Build backend
- Build frontend
- Set up database
- Add tests
- Implement API

Prefer:

- User can generate and approve `goal.md`
- Agent can create a plan from `goal.md` alone
- User can emit milestone tickets to filesystem
- MCP client can render active milestone state
