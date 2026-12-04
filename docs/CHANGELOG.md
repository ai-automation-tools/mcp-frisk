<h1 align="center">📝 Changelog</h1>

<p align="center">
  <em>Suite-wide changes. Each tool's own changes are in <code>tools/&lt;tool&gt;/docs/CHANGELOG.md</code>.</em>
</p>

---

## 2026-12-04

- *Phase 1* Folded mcp-tool-rugpull-gate into this repo with its history, as
  `tools/mcp-tool-rugpull-gate/`, and moved mcp-frisk to `tools/mcp-frisk/`. npm workspaces with
  one lockfile; one CI over both tools on Ubuntu and Windows, with rugpull-gate's Action run from
  its folder; one Pages site with both demos under `/<tool>/` and an index. mcp-frisk's Cronsole
  templates point at the new path (0.2.0); the Action is now
  `ai-automation-tools/mcp-toolkit/tools/mcp-tool-rugpull-gate`.
