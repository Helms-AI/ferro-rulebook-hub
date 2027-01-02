---
description: "Assigns every command to one owning tool, sends architecture questions to the Ferro Architect app over MCP, separates public Ferro from Helms-AI tooling, and forbids ad-hoc scripts."
mode: always
priority: 25
locked: true
rationale: "Keeps public OSS Ferro tooling clean and brand-neutral while eliminating duplicated ad-hoc scripts in favor of domain-owned pure-Ferro CLIs."
---

# Ferro CLI Domains, Public/Org Separation & Zero Random Scripts

- **Tool ownership (zero overlap):** Route every command strictly to its single owning tool:
  1. **`ferro`** (`Helms-AI/ferro`, Public Ferro OSS) — Language compiler, stdlib, multi-target codegen, test runner, `fmt`, and compiler ratchets (`check`, `test`, `build`, `run`, `new`, `fmt`, `ratchet`, `real-app-ratchet`). Never add repo, CI, or UI scripts to compiler core.
  2. **Ferro Architect** (`Helms-AI/ferro-architect`) — The local application that answers architecture questions: surveys, plans, drift, plugger contracts, scaffolding, and Atomic UI audits. It is an app, not a script. See **Architecture questions** below.
  3. **`ferro-kit`** (`Helms-AI/ferro-kit`, Public Ferro OSS) — Generic OSS Ferro developer hygiene, dependency fetching (`deps-fetch`), `semver-check`, `pure-ferro-check`, version stamping, and cross-OS app builds, previews, signing, and packaging for **one repository**. Runs the same way on a developer Mac and in CI, so it never contacts Ferro Architect.
  4. **Single-product app CLIs** (`ferro-designer`, `ferro-desktop`, `ferro-capture`, `ferro-disk`, `ferro-memories`, etc.) — Strictly runtime commands for that single product; never CI guards or cross-repo packaging.
  5. **`ferro-ctl`** (`Helms-AI/ferro-ctl`, internal) — Operations across **all Ferro repositories**: status, previews, branches, pull requests, releases, architecture checks, dependency updates, and drift. Delegates each single-repo build to `ferro-kit`.
  6. **`helms-ctl`** (`Helms-AI/helms-ctl-plugin`, internal) — Helms-AI organization operations outside Ferro: inventory, sites, org secrets, and repo provisioning. `helms-ctl ferro …` forwards to `ferro-ctl`.
- **Architecture questions:** Ask the running Ferro Architect app over MCP (server ID `ferro-architect`, tools `architect_*` and `plugger_*`). Never download, bundle, vendor, or run a `ferro-architect` executable as a script, in CI or locally. The only permitted launch is a client starting the MCP connection. CI has no local app, so `ferro-ctl` asks before a pull request or release and records the answer as the `architecture` commit status.
- **While the tools are being released:** If `ferro-kit` or `ferro-ctl` is not available yet, keep the repository's existing command until its replacement passes there. Do not write a new script to fill the gap.
- **Strict Public-Ferro vs. Helms-AI separation:** Public Ferro repositories (`ferro`, `ferro-theme`, `ferro-ui`, `ferro-charts`, `ferro-plugger`, `ferro-designer`, `ferro-kit`) MUST contain zero Helms-AI org tooling, marketplace logic, or hardcoded org brands so external developers receive clean, brand-neutral OSS Ferro tools. Org-specific themes and extensions plug in externally via typed contracts (`ThemeProvider`, `ThemePatch`, plugger contracts).
- **Zero random scripts:** Never add ad-hoc `scripts/*.mjs`, `scripts/*.js`, `scripts/*.sh`, or `scripts/*.py` for guards, checks, ratchets, packaging, or vendoring; implement and invoke the owning domain CLI instead. Narrow exemptions only: Rulebook's generated `.rules/sync.mjs`, thin release `install.sh` bootstrappers, and explicitly isolated OS host wrappers under `templates/` or `hosts/`.
