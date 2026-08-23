---
name: issue-taxonomy
description: Classify provider-neutral operational findings as issues or inefficiencies, preserve evidence and baselines, and route each class through the correct investigation and resolution workflow.
---

# Issue Taxonomy

## Purpose

Classify operational Findings only after an authorized Decision selects
corrective work. The taxonomy
is provider-neutral: a ticketing adapter maps these classes and states to its
own labels, fields, and transitions without changing their meaning.

## Core Classes

### Issue

An issue is evidence from a user, agent, check, or system that an expected
outcome is not being achieved. The outcome may be incorrect, unavailable,
unsafe, inaccessible, unreliable, or below an agreed quality threshold.

Required evidence:

- the expected outcome or baseline;
- the observed failure or user/agent evidence;
- affected scope and impact;
- an evidence reference, reproduction, or observation method.

Workflow:

1. Deduplicate against open findings with the same outcome and scope.
2. Record and triage the issue; do not assume its cause.
3. Create a falsifiable diagnosis when a causal explanation is proposed.
4. Validate or refute the diagnosis.
5. Apply a treatment only after the required approval and validation gates.
6. Verify the expected outcome is restored before resolving the issue.

Symptoms are evidence records for issues. Diagnoses and treatments are linked
workflow records, not alternative issue classes.

### Inefficiency

An inefficiency is evidence that the expected outcome is being achieved, but at
an avoidable or unacceptable cost in time, money, compute, human effort,
rework, latency, or operational risk. It is not an issue merely because a
better implementation is imaginable; it needs a baseline or comparison that
shows the current cost matters.

Required evidence:

- evidence that the outcome is achieved;
- current cost or resource use;
- baseline, budget, benchmark, or comparison;
- affected scope, impact, and optimization opportunity.

Workflow:

1. Deduplicate against the same completed job and cost dimension.
2. Record the baseline and quantify the waste or opportunity.
3. State an optimization hypothesis and a bounded experiment.
4. Compare experiment results to the baseline.
5. Adopt, defer, or reject the optimization with a decision record.
6. Re-evaluate for regression after adoption when new Evidence is available.

Do not route an inefficiency through diagnosis and treatment unless evidence
shows the outcome itself has become unacceptable. In that case, create or link
an issue and preserve the inefficiency evidence.

## Shared Record Fields

Every Finding must include a stable ID, Evaluation link, kind, title, state,
scope, impact, Evidence references, affected Goal Version or Plan, and owner or
review boundary. Classification, rationale, and corrective-work links belong to
the separate Decision. Keep the canonical fields independent of a tracker's
labels, custom fields, or URL format.

## Provider-Neutral States

Use these logical states and map them in an adapter to provider-specific names:

- `new`: evidence received but not yet triaged;
- `triaged`: classification, scope, impact, and next action are known;
- `investigating`: an issue diagnosis is being tested;
- `experimenting`: an inefficiency optimization is being tested;
- `blocked`: a named dependency or decision prevents progress;
- `awaiting_review`: evidence exists and a human or policy gate must decide;
- `resolved`: outcome restored or optimization adopted and verified;
- `rejected`: evidence was insufficient, duplicate, or the proposed change was
  not worthwhile; retain the decision and evidence.

## Extension Rule

The default taxonomy has two classes. Add another class only when it has a
distinct definition, required evidence, lifecycle, and resolution condition
that cannot be represented as an issue or inefficiency. Until then, record a
proposed class as an open taxonomy decision rather than adding provider labels
or branching workflow logic prematurely.

## Classification Check

Ask in order:

1. Is an expected outcome failing for a user, agent, or system? Classify as an
   `issue`.
2. Is the outcome achieved, but the measured cost is avoidable or beyond an
   accepted baseline? Classify as an `inefficiency`.
3. Is neither claim supported by Evidence? Keep the Finding open and gather
   Evidence; create no provider issue.

When the source comparison or legacy verdict is ambiguous, read
[the Evaluation model](../criticaleye/references/evaluation-model.md) before
classification.

## Failure Modes

Avoid calling all improvement ideas issues, turning an efficiency preference
into a failure without a baseline, diagnosing a cause before recording the
observed evidence, or coupling classification to one provider's labels.
