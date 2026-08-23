---
name: artifact-heavy-goal-setting
description: Generate comparison artifacts such as mockups, workflow diagrams, and risk maps so users can choose better goal directions before implementation.
---

# Artifact-Heavy Goal-Setting Skill

## Purpose

Improve goal quality by generating artifacts that let users compare possible directions in richer context before implementation begins.

## When to use

Use this skill when a user is making product, UX, architecture, positioning, workflow, or build-scope decisions where text-only clarification is too low-bandwidth.

## Candidate artifacts

Generate whichever artifacts best expose tradeoffs:

- product mockups,
- workflow diagrams,
- architecture diagrams,
- user journeys,
- example screens,
- data models,
- ticket examples,
- milestone examples,
- validation plans,
- comparison tables,
- or risk maps.

## MCP-UI document boundary

Render an interactive Goal-shaping Artifact inside the trusted
`GoalStudioDocument` schema by default. Artifact means the inspectable
wireframe, diagram, mockup, comparison, or example output; the renderer payload
and manifest are UI documents.

Use this standard for the UI document that contains an Artifact:

- Framework: `CriticalEye GoalStudioDocument`
- Framework target: `criticaleye-goal-studio-document-v2`
- Standard resource: `criticaleye://ui/ui-document-standard`
- Standard doc: `docs/mcp-ui-remix-v3-document-standard.md`

Only use the restricted Remix/React Router generated-code fallback when the
trusted renderer cannot express the interaction. That package uses
`ui-document.manifest.json`; the v1 `artifact.manifest.json` name is
compatibility input only.

## Procedure

1. Identify the decision the user needs to make.
2. Generate two to four materially different artifact options.
3. For interactive Artifacts, emit a typed Goal Studio UI document. Record a
   concrete fallback reason before generating Remix source.
4. Evaluate each option against the goal, constraints, risks, and target users.
5. Ask the user to choose, reject, or combine directions when needed.
6. Record the decision and rationale in `goal.md` or an artifact note.
7. Convert the selected direction into success criteria or constraints.

## Output requirements

Each artifact comparison should include:

- option name,
- intended use,
- what it makes easier to evaluate,
- framework target for interactive UI artifacts,
- tradeoffs,
- risks,
- and recommendation or decision status.

## Quality bar

Artifacts should reveal meaningful consequences. Do not generate decorative artifacts that do not change the goal, plan, milestone, or validation strategy.
