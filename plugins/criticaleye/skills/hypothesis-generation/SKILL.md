---
name: hypothesis-generation
description: Generate falsifiable milestone hypotheses with evidence requirements, observation methods, and pass/fail conditions.
---

# Hypothesis Generation Skill

## Purpose

Generate falsifiable hypotheses for a milestone so CriticalEye can determine whether the milestone is actually satisfied.

## Inputs

- Active milestone
- Goal success criteria
- Plan assumptions
- Existing observations
- Known risks

## Outputs

- Product hypotheses
- Usability hypotheses
- Technical hypotheses
- Workflow hypotheses
- Agent-execution hypotheses
- Observation methods
- Pass and fail conditions
- Validation tickets

## Procedure

1. Read the active milestone and its exit criteria.
2. Ask: what must be true if this milestone is genuinely successful?
3. Generate hypotheses across product, usability, technical, workflow, and agent-execution categories.
4. For each hypothesis, define evidence required.
5. For each hypothesis, define observation methods.
6. Add pass and fail conditions that are specific enough to evaluate.
7. Link each unresolved hypothesis to at least one validation or observation ticket.
8. Avoid hypotheses that cannot be measured.

## Hypothesis template

```markdown
## hypothesis-001

- Milestone: `milestone-001`
- Category: `workflow`
- Status: `unresolved`

Statement: ...

Why it matters: ...

Evidence required:

- ...

Observation methods:

- ...

Pass condition: ...

Fail condition: ...
```

## Quality bar

A good hypothesis can be supported, contradicted, or left inconclusive by a
future Evaluation. When performing that comparison rather than only generating
the Hypothesis, read
[the Evaluation model](../criticaleye/references/evaluation-model.md). A failed
check execution is not a contradicted Hypothesis.
