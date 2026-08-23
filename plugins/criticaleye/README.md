# CriticalEye Codex Plugin

**Shape the goal. Plan the work. Prove it worked.**

CriticalEye is a Codex plugin for turning rough intent into a durable,
evidence-backed delivery workflow. It helps the user and agent agree on the
outcome before implementation starts, create a risk-first plan of usable
milestones, and check whether the work actually advanced the outcome.

The plugin bundles skills for:

- interviewing and defining goals;
- comparing goal directions with concrete artifacts;
- creating and evaluating vertical-slice plans;
- optimizing milestones around early learning and risk reduction;
- generating hypotheses, validation evidence, and work items;
- evaluating Milestone state and triaging Issues or Inefficiencies;
- mapping the canonical workflow to any configured ticket tracker.

The Goal Owner Skills under `skills/` are their canonical sources and ship as
part of this plugin. Repository-only Operator Skills live separately under
`.agents/skills/`; they are not part of the product bundle.

## Quickstart

Install the free plugin, then start a new Codex session:

```bash
codex plugin marketplace add closedloop-technologies/criticaleye-plugin --ref v1.1.3
codex plugin add criticaleye@criticaleye
```

Ask Codex to make a rough goal concrete, produce a plan with vertical
milestones, or evaluate the evidence for a shipped milestone. The skill keeps
the result in `goal.md`, `plan.md`, milestones, hypotheses, and observations
instead of leaving it only in the conversation.

## MCP Server

The plugin registers the hosted `criticaleye` MCP server at
`https://mcp.criticaleye.ai/mcp`. For a new agent-first goal, tell Codex to
follow `https://mcp.criticaleye.ai/auth.md`; it can start `goal.md` and
`plan.md` before a person claims the Agent Registration. Claim it to unlock
the granted trusted permissions for milestones, evidence, tickets, and other
goal work.

The hosted server registers unprefixed tool names such as `get_goal` and
`update_plan`; Codex supplies the `mcp__codex_apps__criticaleye_` connector
namespace. Goal and plan reads are interactive by default and accept
`response_format: "json"` when an agent needs only the raw data. Focused
responses also carry bounded workflow nudges for incomplete goal, plan,
milestone, assertion, and evidence states.

For an existing goal, Codex can complete the server's OAuth flow and store
the resulting credential. The plugin registration intentionally starts
without a bearer-token environment variable so a new Agent can discover the
anonymous registration path. For unattended or explicitly scoped coding-agent
access, create a key at `https://app.criticaleye.ai/account/api-keys` and add a
user-level MCP override. Both credential paths remain limited to the
organization, goals, and resource actions granted by WorkOS and CriticalEye.

Install the plugin and start a new Codex session so the skills and MCP tools are
loaded:

```bash
codex plugin marketplace add closedloop-technologies/criticaleye-plugin --ref v1.1.3
codex plugin add criticaleye@criticaleye
```

To use a scoped key instead of interactive OAuth, set it before starting Codex:

```bash
export CRITICALEYE_API_KEY='YOUR_SCOPED_API_KEY'
codex mcp add criticaleye \
  --url https://mcp.criticaleye.ai/mcp \
  --bearer-token-env-var CRITICALEYE_API_KEY
```

The user-level `codex mcp add` registration overrides the plugin default for
that Codex home. Remove the override to return to anonymous discovery and
stored OAuth.

The plugin manifest registers the hosted MCP endpoint. The account-free local
`ce-mcp` server remains separately available for local and self-hosted use; see
[MCP.md](./MCP.md) for its resource and tool surface.

## Bundle Boundary

The public bundle contains the 11 skills needed for the CriticalEye workflow:
shape a goal, choose a direction, plan and evaluate vertical slices, generate
and test hypotheses, create work items, and route evidence-backed findings
through the provider-neutral issue taxonomy.

Repository-local Operator Skills and provider integration references are
intentionally excluded. They help maintain CriticalEye itself rather than help
a Goal Owner accomplish the product job-to-be-done.

The release path is reproducible from the canonical bundle. Repository CI runs
`npm run validate:plugin`; an authorized release operator runs
`npm run verify:plugin-release` to perform an isolated Codex install, verify the
hosted MCP discovery resource, and record version, commit, source, and rollback
evidence. Publishing or tagging remains a separately authorized action.

The public mirror is licensed under Apache-2.0. Its root `SOURCE.json` names
the exact canonical commit, rollback reference, release tag, and hash of every
payload file without publishing the private repository's history.

## Compatibility

Most bundled skills can shape work in any repository. The `criticaleye` skill
itself is product context for a CriticalEye repository and expects the local
Goal, Plan, Milestone, and Evidence model described by that Goal.
