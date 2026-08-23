# CriticalEye Codex Plugin

**Shape the goal. Plan the work. Prove it worked.**

This is the public, history-free distribution of the CriticalEye Codex plugin.
It contains the open Goal Owner workflow and hosted MCP registration without
CriticalEye's private operational repository or history.

## Install the pinned release

```bash
codex plugin marketplace add closedloop-technologies/criticaleye-plugin --ref v1.1.3
codex plugin add criticaleye@criticaleye
```

Start a new Codex session, then ask it to make a rough goal concrete, create a
vertical plan, or evaluate a milestone against its evidence.

The plugin registers `https://mcp.criticaleye.ai/mcp`. Anonymous Agents can
begin Goal and Plan shaping; claiming the Agent Registration grants only the
permissions approved by the Goal Owner.

See [`SOURCE.json`](./SOURCE.json) for the exact canonical source commit,
payload hashes, version, and rollback reference. The plugin is licensed under
the [Apache License 2.0](./LICENSE).
