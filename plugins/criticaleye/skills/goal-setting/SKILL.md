---
name: goal-setting
description: Convert an ambiguous user Goal into a durable goal.md document with Success Criteria, constraints, risks, assumptions, and non-goals.
---

# Goal-Setting Skill

## Purpose

Convert an ambiguous user Goal into a durable `goal.md` document that can be used by Goal Owners and Agents without relying on the original conversation transcript.

## When to use

Use this skill when a user provides a rough project idea, product goal, business objective, or implementation target and needs a canonical goal file.

## Inputs

- Rough user goal
- Known constraints
- Target users or beneficiaries
- Existing Goal or Plan documents and Goal-shaping Artifacts, if any
- Open questions or risks

## Outputs

- `goal.md`
- Optional `goal-state/goal.json`
- Follow-up questions only when the missing information would materially change the plan

## Procedure

1. Read existing Goal records and relevant Goal-shaping Artifacts, then use
   [goal-interviewing](../goal-interviewing/SKILL.md) when material goal
   information is unknown.
2. Restate the goal as a falsifiable desired outcome.
3. Identify target users and jobs to be done.
4. Separate desired outcomes from implementation ideas.
5. Capture success criteria that can later be validated.
6. Capture constraints, non-goals, risks, assumptions, and open questions.
7. Record the exact Artifacts and other references that influenced the Goal.
8. Produce `goal.md` in a structure that can be consumed by agents.
9. Mark unresolved assumptions explicitly instead of hiding uncertainty.

## Quality bar

A valid `goal.md` must answer:

- What are we trying to make true?
- Who benefits?
- How will we know if the goal is satisfied?
- What constraints shape the solution?
- What is explicitly out of scope?
- What risks should be validated early?
- What questions remain open?

## Failure modes

Avoid:

- generic success criteria,
- confusing implementation tasks with outcomes,
- burying assumptions,
- omitting non-goals,
- or producing a goal file that still requires the original chat context.
