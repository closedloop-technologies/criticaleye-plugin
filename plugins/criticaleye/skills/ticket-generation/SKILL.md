---
name: ticket-generation
description: Generate traceable build, validation, artifact, research, and observation tickets from the active goal, plan, milestone, and hypotheses.
---

# Ticket Generation Skill

## Purpose

Generate actionable build, validation, artifact, research, and observation tickets from the current goal, plan, active milestone, hypotheses, and goal state.

## Inputs

- `goal.md`
- `plan.md`
- Active milestone
- Existing tickets
- Hypotheses
- Observations
- Target ticket backend

## Outputs

- Build tickets
- Validation tickets
- Artifact tickets
- Research tickets
- Observation tickets
- Stable tags and traceability metadata

An Artifact ticket creates an inspectable representation—such as a wireframe,
diagram, mockup, comparison board, or example output—that makes a Goal choice
concrete. Do not classify ordinary Goal, Plan, Ticket, Evidence, Evaluation, or
UI document persistence as Artifact work.

## Milestones Versus Tickets

A milestone is the vertical capability to deliver and separately validate. A ticket is one
bounded executable step inside that milestone. Tickets may implement,
research, review, create an artifact, or validate; they do not become
milestones merely because they are complete.

Closing all build tickets may support `delivered`; it never sets Milestone
Validation. A validation ticket must produce a named Evaluation with retrievable
Evidence before Validation can move from `unevaluated`.

Before generating an implementation ticket for a material uncertainty, create
the smallest evidence-producing research, artifact, prototype, or validation
ticket that can resolve it. Link that ticket to the decision it unlocks and use
its result to determine whether broader implementation should proceed.

## Procedure

1. Load the active milestone first.
2. Read existing tickets before generating new ones.
3. Generate only tickets that advance the active milestone or validate its hypotheses.
4. Assign stable IDs.
5. Add milestone tags such as `milestone:001`.
6. Add hypothesis tags such as `hypothesis:001` when relevant.
7. Include acceptance criteria that define completion.
8. Avoid duplicate tickets when an equivalent ticket already exists.
9. For learning tickets, state the question, expected evidence, decision it
   unlocks, and stop condition.
10. Emit tickets to the selected backend.

## Ticket quality checklist

Each ticket must include:

- title,
- description,
- type,
- goal ID,
- milestone ID,
- optional hypothesis ID,
- acceptance criteria,
- dependencies,
- tags,
- priority,
- status,
- destination backend.

## Backend strategy

Keep the CriticalEye ticket model canonical and provider-neutral. Use
`goal-state/tickets` as the default local backend, then emit the same stable
ticket ID, traceability fields, acceptance criteria, dependencies, and tags
through a configured tracker adapter.

Do not add a ticketing provider's custom fields to the canonical plan or ticket
model. Put provider-specific authentication, field mapping, state mapping, and
transport behavior in the adapter. The adapter must return the canonical ticket
ID and its provider reference so the evidence trail remains recoverable.

## Failure modes

Avoid:

- duplicate tickets,
- vague acceptance criteria,
- implementation tickets with no milestone link,
- validation tickets with no hypothesis link,
- and tickets that advance non-active work without a deliberate milestone change.
