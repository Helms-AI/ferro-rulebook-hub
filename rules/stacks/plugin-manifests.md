---
description: "Keeps multi-harness plugin manifests in version lockstep and enforces thin, checksum-pinned Ferro CI workflows."
mode: glob
paths:
  - "plugin/**/plugin.json"
  - ".github/workflows/*.yml"
priority: 65
---

# Multi-Harness Plugin Manifests & Thin CI Workflows

Apply this checklist whenever editing plugin manifests or GitHub Actions workflows.

- **Multi-harness manifest lockstep:** Keep `VERSION`, `plugin/plugin.json`, and all harness copies (`plugin/.antigravity-plugin/plugin.json`, `plugin/.claude-plugin/plugin.json`, `plugin/.codex-plugin/plugin.json`, `plugin/.cursor-plugin/plugin.json`) in strict lockstep for version, description, and MCP server entrypoint.
- **Thin CI workflows:** Keep `.github/workflows/*.yml` minimal — delegate logic to pure-Ferro commands (`ferro check --json .`, `ferro test .`, `node .rules/sync.mjs --check`), pin released `Helms-AI/ferro` binaries by tag and SHA-256 checksum, and never embed ad-hoc Python or shell business logic in YAML.
