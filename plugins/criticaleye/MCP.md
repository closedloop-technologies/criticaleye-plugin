# CriticalEye MCP Server

**Shape the goal. Plan the work. Prove it worked.**

The `criticaleye` plugin manifest registers the hosted HTTP MCP server at
`https://mcp.criticaleye.ai/mcp`. The repository also provides a separate local
stdio server named `ce-mcp` for account-free local or self-hosted operation.
Use the local server when CriticalEye Goal, Plan, Evidence, and Artifact data must stay in your own
environment. It keeps the same goal-to-evidence workflow and exposes two
connected product loops:

1. **Shape the goal** through a dynamic, artifact-driven Goal Studio MCP App.
2. **Plan and prove the work** through the existing goal, plan, milestone, ticket, hypothesis, observation, and dashboard resources.

`CRITICALEYE_GOAL_ROOT` names the folder that holds `goal.md`, `plan.md`, and `goal-state/`. It defaults to the server working directory and may point to any accessible local folder.

## Quickstart

Start the local server against an empty or existing Goal folder:

```bash
uv pip install -e '.[mcp]'
CRITICALEYE_GOAL_ROOT=/path/to/criticaleye-goal ce-mcp
```

Then ask your MCP client to turn a rough intent into a goal with non-goals and
success evidence before requesting a plan. The planning path is:

```text
Goal Version -> Success Criteria -> Plan -> usable Milestones -> Hypotheses
Evidence -> Observations -> Evaluations -> Findings -> Decisions
```

## Launch

The default entry point includes Goal Studio and the existing planning server:

```bash
uv pip install -e '.[mcp]'
CRITICALEYE_GOAL_ROOT=/path/to/criticaleye-goal ce-mcp
```

Install the BAML extra to enable generated UI options and BAML-directed image generation:

```bash
uv pip install -e '.[mcp,baml]'
```

The MCP extra pins the current Python SDK v2 beta (`mcp==2.0.0b1`). The pin is intentional while the v2 line is pre-release and may contain breaking changes between betas.

## Provider and model

Set these MCP-server environment variables to enable BAML-backed declarative UI option generation and visual direction:

```json
{
  "CRITICALEYE_GOAL_ROOT": "/absolute/path/to/criticaleye-goal",
  "CRITICALEYE_BAML_PROVIDER": "openai-responses",
  "CRITICALEYE_BAML_MODEL": "gpt-5-mini",
  "OPENAI_API_KEY": "..."
}
```

Supported BAML providers are `openai`, `openai-responses`, `anthropic`, `google-ai`, `openrouter`, and `openai-generic`. Credentials stay in the host environment and are never written to stored records, Artifact payloads, events, or tool output.

For an OpenAI-compatible self-hosted endpoint such as Ollama, vLLM, or LiteLLM, set `CRITICALEYE_BAML_PROVIDER=openai-generic`, provide `CRITICALEYE_BAML_BASE_URL`, and optionally set `CRITICALEYE_BAML_API_KEY`.

Configure the server-side image renderer independently:

```json
{
  "CRITICALEYE_IMAGE_PROVIDER": "openai-responses",
  "CRITICALEYE_IMAGE_MODEL": "gpt-5.6",
  "CRITICALEYE_IMAGE_API_BASE": "https://api.openai.com/v1",
  "CRITICALEYE_IMAGE_TIMEOUT_SECONDS": "180",
  "OPENAI_API_KEY": "..."
}
```

BAML creates a typed visual brief containing the final prompt, alt text, caption, style, composition, negative constraints, size, quality, and background. The image renderer consumes that brief and returns validated image bytes. See `docs/baml-image-generation.md`.

## Goal Studio lifecycle

```text
rough intent
  ↓
create_goal_session
  ↓
text + images + wireframes + diagrams + comparisons + decisions
  ↓
submit_goal_studio_events
  ↓
compile_goal_version
  ↓ exact human approval
approve_goal_version
  ↓
create_plan_from_approved_goal_version
  ↓
goal.md → plan.md → milestones → tickets → hypotheses → observations
```

Goal exploration is durable before planning. A plan cannot be generated through the new flow until an exact Goal Version revision has been approved.

## MCP Apps composition

CriticalEye uses the official MCP Python SDK v2 `Apps` extension:

- Goal Studio tools are registered with `Apps.tool(resource_uri=...)`.
- The app resource is registered with `Apps.add_html_resource(...)`.
- The host receives the exact `text/html;profile=mcp-app` MIME type.
- `submit_goal_studio_events` is app-only.
- Other Goal Studio tools are available to both the model and the app.
- The server advertises the `io.modelcontextprotocol/ui` extension.

The stable app shell initializes through MCP Apps JSON-RPC, consumes tool `structuredContent`, calls same-server tools through the host, updates model context, and reports size changes.

## Goal Studio resources

- `ui://criticaleye/goal-studio`
- `criticaleye://goal-sessions/{session_id}`
- `criticaleye://goal-sessions/{session_id}/document`
- `criticaleye://goal-sessions/{session_id}/events`
- `criticaleye://goal-sessions/{session_id}/versions/current`
- `criticaleye://goal-sessions/{session_id}/versions/{revision}`
- `criticaleye://goal-sessions/{session_id}/artifacts/{artifact_id}/revisions/{revision}`
- `criticaleye://goal-sessions/{session_id}/tasks/{task_id}`

The older `/contract` resource paths and `*_goal_contract` tool names remain
compatibility aliases for existing clients. New integrations should use Goal
Version resources and tools; every generated Plan names the exact
`goal_version_id` it pursues.

## Goal Studio tools

- `create_goal_session`
- `show_goal_studio`
- `submit_goal_studio_events`
- `request_goal_artifact`
- `generate_goal_ui_options`
- `get_image_generation_configuration`
- `generate_goal_image`
- `run_goal_studio_task`
- `evaluate_goal_session`
- `compile_goal_version`
- `approve_goal_version`
- `create_plan_from_approved_goal_version`

`get_image_generation_configuration` reports whether the BAML visual director and image renderer are ready without returning secret values.

`generate_goal_image` always invokes the real BAML-directed generation pipeline. It returns a typed configuration, validation, or provider error when generation cannot run.

`request_goal_artifact` prefers real image generation when both the BAML planner and renderer are configured, but preserves the constrained SVG fallback for offline and unconfigured goals.

`run_goal_studio_task` persists task state for Artifact generation, image
generation, BAML UI generation, readiness review, and Goal Version compilation.
Current stdio deployments execute the operation inline. Clients can retrieve
the durable task handle later, and the record can map to protocol-level MCP
Tasks without changing the Artifact model.

## Existing planning resources

- `criticaleye://goal` and `criticaleye://plan`
- `criticaleye://state/goal` and `criticaleye://state/plan`
- `criticaleye://milestones/active`
- `criticaleye://tickets/active`
- `criticaleye://hypotheses/active`
- `criticaleye://success-criteria`
- `criticaleye://observations/active`
- `criticaleye://ui/active-milestone-dashboard`
- `criticaleye://ui/ui-document-standard`

`criticaleye://ui/artifact-standard` remains a deprecated v1 resource alias.

The active Milestone Markdown and `summarize_active_milestone` response expose
work, Delivery, and Validation independently. Any non-unevaluated Validation
includes its Evaluation ID and Evidence references; legacy `complete` fails
closed to delivered but unevaluated.

The legacy alignment, removal-confirmation, and active-milestone MCP Apps remain available for compatibility through SDK v2 Apps resources.

The hosted MCP service exposes `record_evidence_observation` for canonical
Observations and `evaluate_milestone_evidence` for paid Evaluations. The former
requires Goal Version lineage, method, population, time window, Metric scale,
and at least one retrievable Evidence source. The latter returns a versioned
Evaluation envelope, Observations, and open Findings; provider or execution
failure is reported separately and no evaluator mutates a Goal or Plan. The v1
`record_observation` tool remains an explicitly unstructured compatibility
endpoint.

The local planning server exposes `evaluate_goal_document`. The v1
`evaluate_goal_artifact` tool remains a deprecated compatibility alias and
evaluates the Goal document; it does not evaluate a Goal-shaping Artifact.

## Dynamic UI contract

BAML is an internal generation adapter, not an MCP dependency exposed to clients. Models produce typed Goal Studio UI documents containing inspectable Artifacts and semantic actions.

The trust order is:

1. **Declarative:** a typed `GoalStudioDocument` uses the stable block vocabulary.
2. **Composed:** the document uses deployment-installed renderer components.
3. **Generated code:** a restricted Remix/React Router package is allowed only when the trusted renderer cannot represent the required interaction.

The default renderer is `ui://criticaleye/goal-studio`. It owns all executable HTML, CSS, and JavaScript. Goal Studio UI documents may contain structured text, image references, geometry, graph data, bindings, and semantic commands, but not arbitrary executable code.

The full schema and interaction model are documented in `docs/dynamic-goal-studio.md`.

## Structured human decisions

Meaningful app interactions are submitted as revision-bound events rather than copied conversation summaries. Events record:

- actor,
- exact base revision,
- target block and element,
- semantic operation,
- rationale,
- and timestamp.

Supported operations include accepting or rejecting artifacts, selecting or merging alternatives, editing text, moving or resizing wireframe nodes, reversing diagram edges, annotating image regions, and requesting revisions.

The server rejects stale writes with a conflict response rather than silently overwriting newer state.

## Artifact storage

```text
goal-state/
  goal-sessions/
    <session-id>/
      session.json
      document.json
      events.jsonl
      contracts/<revision>.json
      artifacts/<artifact-id>/revisions/<revision>.json
      media/<artifact-id>/image.<ext>
      media/<artifact-id>/generation.json
      tasks/<task-id>.json
```

Approved Goal, Plan, Milestone, Hypothesis, and Ticket records continue to use the existing portable Markdown and JSON layout.

## Validation boundary

Declarative output is validated for:

- supported block types,
- unique identifiers,
- valid parent and artifact references,
- approved semantic actions,
- bounded content sizes,
- structured geometry and graph data,
- and safe resource metadata.

Runtime-generated source receives stronger validation because schema conformance does not prove that JSX compiles, renders, or is safe. See `docs/mcp-ui-remix-v3-document-standard.md`.

## Image boundary

Image generation has two server-side stages:

1. BAML `PlanImageGeneration` converts goal context into a typed visual brief.
2. The configured renderer uses the OpenAI Responses `image_generation` tool and returns image bytes.

CriticalEye validates:

- the BAML prompt, alt text, caption, and parameter vocabulary,
- provider response JSON,
- base64 encoding,
- decoded image size,
- and PNG, JPEG, or WebP magic bytes.

Generated media and a non-secret generation record are persisted beneath the goal session. The image artifact keeps the same source, alt text, caption, annotations, provenance, and revision contract used by the existing renderer.

Provider credentials stay on the server. Remote image API bases must use HTTPS; cleartext HTTP is permitted only for localhost development endpoints.

The original constrained SVG adapter remains available as a deterministic fallback when an ordinary image artifact is requested without a configured planner and renderer. Explicit `generate_goal_image` calls never report that placeholder as a successful generated image.

See `docs/baml-image-generation.md` for the complete contract.

## BAML option generation

`generate_goal_ui_options` reuses the existing BAML provider selection and `UiOptionSet` schema. Each option becomes:

1. an editable wireframe artifact,
2. a preserved source `UiDocument` in provenance,
3. and an option in a Goal Studio comparison board.

The user can select, merge, edit, or reject these directions in the same goal as text, images, and domain models.

## Approval gate

`compile_goal_version` creates a new immutable revision.
`approve_goal_version` only approves the current revision. The approval record
includes the actor, comment, and time.

`create_plan_from_approved_goal_version` refuses to write planning records
until an exact Goal Version is approved. Once approved, the generated Goal
state and Plan include the exact `goal_version_id` and approved Artifact
revision references.

## Compatibility

The existing `create_goal_from_alignment` endpoint remains available for older clients, but the preferred sequence is:

```text
create_goal_session
→ generate and review artifacts
→ compile_goal_version
→ approve_goal_version
→ create_plan_from_approved_goal_version
```

The declarative-first standard is exposed at
`criticaleye://ui/ui-document-standard`. The v1
`criticaleye://ui/artifact-standard` resource remains a compatibility alias.
Generated Remix source is a restricted fallback instead of the default Goal
Studio UI document format.
