---
description: "Contract isolation, lockfile SHA-256, guarded kernel, and MCP boundary rules for ferro-plugger and provider repos."
mode: always
priority: 60
locked: false
---

# Plugger Contract & OS Boundary Invariants

- **Zero FFI outside `providers/`:** Raw `extern fn` declarations and OS-specific symbols (`objc_msgSend`, `webkit_web_view_new`, `gtk_window_*`, `CreateWindowExA`, `dom_*`) MUST live exclusively inside their owning `providers/<os>/` module (checked by Ferro Architect's `plugger_governance` MCP tool, `G002`/`G003`).
- **Cryptographic lockfile integrity:** Every `plugger*.lock` (`schema_version: 1`) MUST carry verified FIPS 180-4 SHA-256 source digests and allowlisted shell-safe `link_flags` (`G004`).
- **Guarded kernel & MCP boundary:** Route privileged OS/IPC/LLM calls through the fail-closed 9-stage `GuardedPipeline` + `DeadLetterSink`, and keep MCP servers strictly on the `MCP -> CLI` subprocess boundary.
