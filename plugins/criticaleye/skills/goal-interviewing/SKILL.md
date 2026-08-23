---
name: goal-interviewing
description: Interview a user to turn an ambiguous request into a decision-ready goal with confirmed facts, assumptions, boundaries, success evidence, and open questions.
---

# Goal Interviewing

## Purpose

Elicit only the information needed to define a useful goal without making the
user reconstruct context the repository already contains. This skill produces
a reliable handoff to `goal-setting`, not an implementation plan.

## When To Use

Use when a user has a rough outcome, product idea, problem statement, or
requested change and any material part of the goal is ambiguous. Read existing
repository records and documents first. Do not interview the user about facts already present
in the repository unless they may be stale or disputed.

## Interview Principles

- Ask one high-leverage question at a time. Do not send a questionnaire.
- Explain the decision the answer unlocks when the question is not obvious.
- Prefer concrete examples, comparisons, and tradeoffs over abstract labels.
- Separate confirmed user input from working assumptions and recommended
  defaults.
- Treat a user decision as authoritative; do not repeatedly relitigate it.
- Stop asking when remaining uncertainty would not materially change the goal
  or its first validation step.
- For sensitive goals, obtain consent before recording sensitive details and
  avoid presenting professional advice as fact.

## Procedure

1. Read the request, relevant repository state, active goals, and known
   constraints. Summarize only the facts that affect the interview.
2. Identify the highest-risk unknown. Use this order unless context makes a
   different order more important:
   - desired change and beneficiary;
   - success evidence and time horizon;
   - scope, non-goals, and unacceptable outcomes;
   - constraints, dependencies, and available resources;
   - risks, assumptions, and ownership.
3. Ask one concise question that resolves the highest-risk unknown. Offer
   bounded options only when they reflect real choices; otherwise allow a
   natural answer.
4. After each answer, record it as one of: `confirmed`, `assumption`,
   `recommended default`, `decision`, or `open question`.
5. Reflect the resulting goal in a short provisional statement. Ask for
   correction only when the interpretation could affect scope or success.
6. Repeat until the goal passes the exit criteria below.
7. Hand off the structured result to `goal-setting` for `goal.md` and, when
   appropriate, `goal-state/goal.json`.

## Question Patterns

Use the smallest applicable set.

| Unknown    | Question pattern                                                             | Decision unlocked                    |
| ---------- | ---------------------------------------------------------------------------- | ------------------------------------ |
| Outcome    | "What should be true or easier for whom when this succeeds?"                 | Goal statement and beneficiary       |
| Evidence   | "What observation would convince you this worked?"                           | Success criteria and validation      |
| Scope      | "What should this explicitly not become in the first version?"               | Non-goals and milestone boundaries   |
| Tradeoff   | "Which matters more here: speed, cost, quality, control, or reversibility?"  | Design constraints                   |
| Constraint | "What deadline, budget, platform, policy, or dependency cannot move?"        | Feasibility and sequencing           |
| Risk       | "What failure would make this effort unacceptable even if part of it works?" | Early validation and safety boundary |

## Exit Criteria

End the interview when the handoff can answer all of these:

- What desired outcome should become true, for whom, and why now?
- What observable evidence distinguishes success from a plausible but failed
  outcome?
- What is in scope, explicitly out of scope, and deferred?
- Which constraints and tradeoffs shape the solution?
- Which facts are confirmed, which are assumptions, and which questions remain?
- What risk needs validation before substantial implementation?

## Handoff Format

```markdown
## Goal Interview Summary

Desired outcome: ...
Beneficiaries: ...
Why now: ...

Confirmed user input:

- ...

Success evidence:

- ...

In scope:

- ...

Out of scope / deferred:

- ...

Constraints and tradeoffs:

- ...

Working assumptions:

- ...

Open questions:

- ...

First risk to validate: ...
```

## Failure Modes

Avoid converting an implementation request directly into a goal, using
unmeasurable success language, treating guesses as user decisions, continuing
to question already-settled choices, or hiding unresolved constraints in prose.
