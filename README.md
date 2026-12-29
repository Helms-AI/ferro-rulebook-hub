# ferro-hub (Rulebook Hub)

Centralized Rulebook hub for the Ferro family of repositories (ferro, ferro-plugger, ferro-ui, ferro-harness-detection, ferro-acp, ferro-desktop, ferro-capture).

## Required Packs

Always applied whenever this hub is used: `base`

## Packs

- **`app`** — Rules for Ferro applications and ecosystem tools (desktop, capture, harness-detection, acp). (1 local rules)
- **`base`** **[required]** — Baseline shared rules for any repository (5 local rules)
- **`compiler`** — Rules for the core Ferro language and self-hosted compiler repository. (1 local rules)
- **`plugger`** — Rules for ferro-plugger and compile-time OS provider repositories. (1 local rules)
- **`ui`** — Rules for ferro-ui and cross-platform UI template repositories. (1 local rules)

## Rules Catalog

| Rule | Mode | Paths | Policy | Description |
| :--- | :--- | :--- | :--- | :--- |
| `rules/global/core.md` | `always` | — | locked | Enforces strict repository segregation across the Ferro family; no application functionality may enter Helms-AI/ferro. |
| `rules/global/cross-repo-session-handoff.md` | `always` | — | locked | Requires AI harnesses to spawn dedicated per-repo sessions and pass structured handoffs instead of directly editing across repositories. |
| `rules/global/gitflow-semver.md` | `always` | — | locked | Standardizes GitFlow branching, SemVer lockstep, worktree cleanup, and canonical Rulebook discipline across Ferro repos. |
| `rules/global/pure-ferro-patterns.md` | `always` | — | locked | Enforces 100% pure Ferro core code, zero-vtable traits, GoF/EIP design patterns, and machine-first JSON outputs. |
| `rules/global/tdd-and-perf.md` | `always` | — | locked | Mandates Red-Green-Refactor TDD and hard compile/runtime/size non-regression budgets across Ferro repos. |
| `rules/stacks/app.md` | `always` | — | — | Standards for Ferro ecosystem applications and CLI/daemon tools (pinned releases, zero secret leaks, fail-closed validation). |
| `rules/stacks/compiler.md` | `always` | — | — | Compiler-specific self-hosting, ratchet, blood oracle, and cross-target invariants for Helms-AI/ferro. |
| `rules/stacks/plugger.md` | `always` | — | — | Contract isolation, lockfile SHA-256, guarded kernel, and MCP boundary rules for ferro-plugger and provider repos. |
| `rules/stacks/ui.md` | `always` | — | — | Atomic Design, WCAG AA theme TCK, pluggable UI seams, and Anti-AI-Slop invariants for ferro-ui and UI apps. |

## Subscribe from a Project or Globally

```bash
rulebook hub subscribe --hub ferro-hub --packs base
rulebook hub subscribe --global --hub ferro-hub --packs base
```
