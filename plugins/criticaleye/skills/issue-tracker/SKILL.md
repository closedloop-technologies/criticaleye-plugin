---
name: issue-tracker
description: Defines a minimal stand-alone issue tracker specification for Symphony-compatible systems. Use when designing, implementing, or reviewing a tracker abstraction for tools like Jira, Linear, GitHub Issues, or a custom tracker, where only the smallest feature set required by Symphony should be supported.
metadata:
  author: criticaleye
  version: '1.0'
---

# Issue Tracker

This skill defines the minimum issue-tracker contract needed by a Symphony-style orchestrator.

Use this skill when you need to:

- design a tracker abstraction for Symphony
- build a tracker-backed queue of work items
- normalize tracker data from Jira, Linear, GitHub Issues, or a custom system
- review whether a tracker implementation exposes the minimum required behavior

Classify every operational finding with
[issue-taxonomy](../issue-taxonomy/SKILL.md) before mapping it into a tracker.
The tracker is a transport and lifecycle adapter; it must not redefine the
meaning of an `issue` or `inefficiency`.

## Boundary

This is intentionally narrow.

It specifies the smallest stand-alone issue tracker that can support Symphony's polling,
reconciliation, and terminal-work cleanup loop.

It does not try to define a full product like Jira or Linear. The following are out of scope unless
another skill or product spec adds them:

- comments
- attachments
- PR links
- rich search
- projects, teams, sprints, and epics
- permissions models
- webhooks and notifications
- custom fields beyond the normalized issue model

## Required Outputs

When using this skill, produce these four things explicitly:

1. the normalized issue model
2. the minimum mutation and query surface
3. the Symphony-facing adapter contract
4. the out-of-scope list, so the implementation does not overbuild
5. the taxonomy and state mapping used by the selected tracker

## Core Rule

Symphony only requires a tracker to provide durable issues, mutable issue state, and enough read
APIs to:

- fetch dispatch candidates in active states
- reconcile the current state of specific issues
- enumerate issues already in terminal states for workspace cleanup

The orchestrator does not require tracker-side comments, PR automation, or workflow authoring.

## Reference

The canonical detailed spec for this skill is:

- [references/SPECIFICATION.md](references/SPECIFICATION.md)
