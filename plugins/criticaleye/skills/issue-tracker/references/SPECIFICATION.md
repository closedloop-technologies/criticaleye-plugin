# Minimal Stand-Alone Issue Tracker Specification

Status: Draft v1

Purpose: Define the minimum issue-tracker feature set required by Symphony-compatible orchestration.

## 1. Problem Statement

Symphony needs a durable system of record for work items.

That system does not need the full feature surface of Jira, Linear, or GitHub Issues. It only
needs enough structure to represent issues, move them through named states, and let the
orchestrator read those issues reliably.

This specification defines that minimum system.

## 2. Design Goals

- Support a stand-alone issue tracker with durable issue storage.
- Support external agents or humans changing issue state over time.
- Provide a stable normalized issue model for Symphony.
- Provide the minimum queries needed for dispatch, reconciliation, and cleanup.
- Stay portable across trackers with very different native schemas.

## 3. Non-Goals

- Rich collaboration features such as comments, mentions, reactions, and notifications.
- Product-management features such as projects, sprints, milestones, and roadmaps.
- Code-hosting features such as pull requests, commits, and review state.
- Fine-grained permissions or multi-tenant administration.
- Full-text search, analytics, dashboards, or reporting.
- Workflow authoring beyond setting an issue's current state string.

## 4. Conformance Model

An implementation is compliant with this specification if it provides:

1. the issue data model in Section 5
2. the mutation surface in Section 6
3. the query surface in Section 7
4. the normalization rules in Section 8

Anything else is optional.

## 5. Core Domain Model

### 5.1 Issue

An issue is the single primary entity in this specification.

Required fields:

| Field            | Type                 | Rules                                                                                                                                                                                         |
| ---------------- | -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`             | string               | Stable internal identifier. Immutable after creation.                                                                                                                                         |
| `identifier`     | string               | Human-readable key such as `ABC-123`. Immutable after creation. If a tracker has no separate key, it may duplicate `id`.                                                                      |
| `title`          | string               | Non-empty summary of the work item.                                                                                                                                                           |
| `classification` | string               | Required canonical class. Use `issue` when an expected outcome fails and `inefficiency` when the outcome succeeds at unacceptable cost. Other values require a documented taxonomy extension. |
| `description`    | string or null       | Free-form body, typically Markdown or plain text.                                                                                                                                             |
| `priority`       | integer or null      | Lower numbers mean higher priority. `null` is allowed if unsupported.                                                                                                                         |
| `state`          | string               | Current workflow state name. Non-empty.                                                                                                                                                       |
| `branch_name`    | string or null       | Optional branch hint. `null` if unsupported or unset.                                                                                                                                         |
| `url`            | string or null       | Stable human-openable URL if available. `null` is allowed.                                                                                                                                    |
| `labels`         | list of strings      | Zero or more labels. Returned normalized to lowercase, unique values.                                                                                                                         |
| `blocked_by`     | list of blocker refs | Zero or more upstream blockers. Empty list if unsupported or none exist.                                                                                                                      |
| `created_at`     | timestamp or null    | Creation timestamp in RFC 3339 format. `null` allowed only if unknown.                                                                                                                        |
| `updated_at`     | timestamp or null    | Last mutation timestamp in RFC 3339 format. `null` allowed only if unknown.                                                                                                                   |

### 5.2 Blocker Ref

Each entry in `blocked_by` must have this shape:

| Field        | Type           | Rules                                                      |
| ------------ | -------------- | ---------------------------------------------------------- |
| `id`         | string or null | Stable internal identifier of the blocking issue if known. |
| `identifier` | string or null | Human-readable identifier of the blocker if known.         |
| `state`      | string or null | Current state of the blocker if known.                     |

Trackers that do not model dependencies natively must still return `blocked_by`, but may always
return `[]`.

### 5.3 Finding Taxonomy

The canonical taxonomy is independent of tracker-specific labels or issue
types. An `issue` is evidence that an expected outcome failed. An
`inefficiency` is evidence that the outcome succeeded but consumed avoidable or
unacceptable time, money, compute, human effort, rework, latency, or risk.

Every adapter must preserve `classification` on reads and writes. It may map it
to labels, custom fields, issue types, or a title prefix, but must document the
mapping. Do not map an inefficiency into a symptom/diagnosis/treatment workflow
unless the expected outcome also fails.

Additional classes are allowed only after their definition, evidence
requirements, lifecycle, and terminal conditions are documented.

### 5.4 State Model

The tracker must support named issue states as plain strings.

This specification does not require a dedicated state registry API. Symphony classifies states
through its own configuration, for example:

- active states
- terminal states

The tracker only needs to persist and return the current state string on each issue.

## 6. Required Mutations

This is the minimum mutation surface needed for the tracker to function as a stand-alone system.

Symphony does not require the orchestrator itself to call these methods, but the tracker must make
them possible so issues can exist and change state over time.

### 6.1 Create Issue

Create a new issue with at least:

- `title`
- `classification`
- `state`

Optional creation fields:

- `description`
- `priority`
- `branch_name`
- `url`
- `labels`
- `blocked_by`

The tracker must assign:

- `id`
- `identifier`
- `created_at`
- `updated_at`

### 6.2 Update Issue

Update any mutable issue field except:

- `id`
- `identifier`
- `created_at`

`updated_at` must advance whenever a successful update changes persisted issue data.

### 6.3 Transition Issue State

An issue's `state` must be mutable after creation.

This may be implemented as a specialized transition call or as a normal field update. The
specification only requires that state changes are possible and visible through subsequent reads.

### 6.4 No Hard Delete Requirement

Hard deletion is out of scope and not required.

For Symphony compatibility, implementations should prefer terminal states over deletion so historic
issue references remain valid during reconciliation and cleanup.

## 7. Required Query Surface

The tracker must expose reads sufficient for Symphony's three orchestration needs.

The transport is intentionally unspecified. These operations may be implemented over HTTP, GraphQL,
CLI, local database access, or an in-process adapter.

### 7.1 List Issues by State

Return issues whose current `state` is in a supplied set of state names.

Required inputs:

- `states`: non-empty list of strings

Optional inputs:

- `limit`: positive integer
- `cursor`: opaque pagination token

Required behavior:

- only current issues are returned
- pagination must be deterministic if supported
- every returned issue must conform to Section 5

Symphony uses this operation to fetch dispatch candidates in active states and to enumerate terminal
issues during cleanup.

### 7.2 Get Issues by ID

Return the current record for each requested issue ID.

Required inputs:

- `ids`: non-empty list of strings

Required behavior:

- response order does not need to match request order as long as IDs are present
- missing issues must be represented explicitly, either by omission plus documented behavior or by a
  tombstone-like not-found result
- successful results must conform to Section 5

Symphony uses this operation for reconciliation of already running or claimed issues.

### 7.3 Optional Query Consolidation

An implementation may collapse Sections 7.1 and 7.2 into a single generic query method if it still
supports these exact filter modes:

- by `states`
- by `ids`

If a generic query exists, its documented behavior must still preserve the guarantees above.

## 8. Normalization Rules

Because this specification is intended to sit above different trackers, normalization is mandatory.

### 8.1 Required Normalization

- `labels` must be lowercase on read.
- duplicate labels must be removed on read.
- `priority` must be mapped to an integer where lower numbers are more urgent.
- timestamps must use RFC 3339 strings when serialized.
- `blocked_by` must always be present as a list.
- absent optional scalar fields must be returned as `null`, not omitted.

### 8.2 Field Mapping Guidance

Portable adapters should map common tracker concepts like this:

| Native concept          | Normalized field |
| ----------------------- | ---------------- |
| issue number, key, slug | `identifier`     |
| database ID, node ID    | `id`             |
| status, state           | `state`          |
| priority enum           | `priority`       |
| tags, labels            | `labels`         |
| linked blocking issues  | `blocked_by`     |
| branch suggestion       | `branch_name`    |

## 9. Behavioral Requirements

### 9.1 Durability

Created and updated issues must persist across process restarts.

### 9.2 Read-After-Write

The tracker should provide read-after-write consistency for a single issue whenever practical.

If the implementation is eventually consistent, that delay must be documented because it affects
Symphony reconciliation behavior.

### 9.3 Stable Identity

`id` and `identifier` must remain stable for the life of the issue.

### 9.4 Timestamp Semantics

- `created_at` must describe when the issue was first persisted.
- `updated_at` must describe the most recent persisted mutation time.

## 10. Symphony Adapter Contract

An adapter exposing this tracker to Symphony must be able to implement the following logical
methods:

```text
list_active_issues(active_states) -> [Issue]
get_issues(ids) -> [Issue or not-found]
list_terminal_issues(terminal_states) -> [Issue]
```

These are logical methods, not a required wire protocol.

They can be implemented directly, or by composing the query surface from Section 7.

## 11. Explicitly Out of Scope

The following features are intentionally omitted from this specification:

- comments and conversation threads
- file attachments
- assignees
- watchers and subscribers
- milestones, epics, projects, and sprints
- estimates
- issue templates
- saved searches
- notifications
- permissions and roles
- audit logs
- pull requests, branches beyond `branch_name`, commits, and code review metadata
- workflow transition rules beyond storing the resulting state string

## 12. Example Normalized Record

```json
{
  "id": "9f4de7d2",
  "identifier": "OPS-42",
  "title": "Investigate flaky CI worker",
  "classification": "issue",
  "description": "Intermittent failures on linux-arm runners.",
  "priority": 2,
  "state": "In Progress",
  "branch_name": "ops-42-investigate-flaky-ci-worker",
  "url": "https://tracker.example/issues/OPS-42",
  "labels": ["ci", "ops"],
  "blocked_by": [
    {
      "id": "1ad2",
      "identifier": "OPS-40",
      "state": "Todo"
    }
  ],
  "created_at": "2026-04-01T10:15:00Z",
  "updated_at": "2026-04-09T18:42:00Z"
}
```

## 13. Minimal Implementation Checklist

An implementation is complete for this spec when all of the following are true:

- issues can be created and updated durably
- issue state can change after creation
- issues can be listed by state
- issues can be fetched by ID
- the normalized fields in Section 5 are always returned
- every issue preserves a documented classification
- nullability and normalization rules in Section 8 are honored
- unsupported richer features are left out rather than partially invented
