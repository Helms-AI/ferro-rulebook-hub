---
description: "Standards for Ferro ecosystem applications and CLI/daemon tools (pinned releases, zero secret leaks, fail-closed validation)."
mode: always
priority: 60
locked: false
---

# Ferro Application & Tooling Standards

- **Pinned released toolchains:** Pin released `Helms-AI/ferro` binaries in CI and depend on sibling Ferro frameworks (`ferro-plugger`, `ferro-ui`, `ferro-harness-detection`, `ferro-acp`) strictly through typed contracts and verified lockfiles—never relative cross-repo source hacks.
- **Zero secret leakage:** Never read, log, print, or serialize API keys, OAuth tokens, `.env` secrets, or MCP `env` values into stdout, telemetry, snapshots, or error messages.
- **Fail-closed inputs & JSON CLIs:** Validate all external paths, executable allowlists, and untrusted payloads fail-closed, and expose deterministic `schema_version: 1` `--json` output on CLI verbs.
