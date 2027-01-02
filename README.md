# ferro-hub (Rulebook Hub)

Centralized Rulebook hub for the Ferro family of repositories (ferro, ferro-theme, ferro-ui, ferro-charts, ferro-designer, ferro-plugger, ferro-kit, ferro-harness-detection, ferro-acp, ferro-desktop, ferro-capture).

## Required Packs

Always applied whenever this hub is used: `base`

## Packs

- **`app`** — Rules for Ferro applications and ecosystem tools (desktop, capture, harness-detection, acp). (5 local rules)
- **`base`** **[required]** — Baseline shared rules for any repository (14 local rules, 2 policies)
- **`compiler`** — Rules for the core Ferro language and self-hosted compiler repository. (1 local rules, 1 policies)
- **`plugger`** — Rules for ferro-plugger and compile-time OS provider repositories. (3 local rules)
- **`ui`** — Rules for ferro-ui and cross-platform UI template repositories. (4 local rules)

## Rules Catalog

| Rule | Mode | Paths | Policy | Description |
| :--- | :--- | :--- | :--- | :--- |
| `rules/global/blood-parity-first.md` | `always` | — | locked | Requires inspecting the read-only Blood oracle before designing Ferro core features and following Blood's proven design verbatim unless explicitly justified. |
| `rules/global/centralized-workflows.md` | `always` | — | locked | Requires all Ferro repositories to use only a thin .github/workflows/ferro.yml caller pinned to one released Helms-AI/ferro-workflows version. |
| `rules/global/cli-domains-and-no-scripts.md` | `always` | — | locked | Assigns every command to one owning tool, sends architecture questions to the Ferro Architect app over MCP, separates public Ferro from Helms-AI tooling, and forbids ad-hoc scripts. |
| `rules/global/core.md` | `always` | — | locked | Enforces strict repository segregation across the Ferro family; no application functionality may enter Helms-AI/ferro. |
| `rules/global/cross-repo-session-handoff.md` | `always` | — | locked | Requires AI harnesses to spawn dedicated per-repo sessions and pass structured handoffs instead of directly editing across repositories. |
| `rules/global/gitflow-semver.md` | `always` | — | locked | Standardizes GitFlow branching, SemVer lockstep, worktree cleanup, and canonical Rulebook discipline across Ferro repos. |
| `rules/global/northstar-project-management.md` | `always` | — | — | Require Northstar for project management across all Ferro repositories and route Northstar friction to a dedicated Helms-AI/northstar self-improvement session via agent-bus. |
| `rules/global/package-naming-taxonomy.md` | `always` | — | locked | Defines Ferro's three repo archetypes, monorepo-first dotted sub-packages, canonical 10-domain vocabulary, 1:1 surface mapping, plane separation, and grandfathered repos. |
| `rules/global/pure-ferro-patterns.md` | `always` | — | locked | Enforces 100% pure Ferro core code, zero-vtable traits, abstraction-driven naming (no gof/eip names), proven design patterns, and machine-first JSON outputs. |
| `rules/global/tdd-and-perf.md` | `always` | — | locked | Mandates Red-Green-Refactor TDD and hard compile/runtime/size non-regression budgets across Ferro repos. |
| `rules/stacks/app.md` | `always` | — | — | Standards for Ferro ecosystem applications and CLI/daemon tools (pinned releases, zero secret leaks, fail-closed validation). |
| `rules/stacks/atomic-ui-architecture.md` | `always` | — | locked | Enforces 1-component-per-file Atomic Design, the 5-layer acyclic UI DAG, share-first composition, full ThemeTokens parameterization, and the Ferro Architect atomic audit. |
| `rules/stacks/compiler.md` | `always` | — | — | Compiler-specific self-hosting, ratchet, blood oracle, and cross-target invariants for Helms-AI/ferro. |
| `rules/stacks/ferro-compiler-pitfalls.md` | `glob` | `**/*.ferro` | — | Self-hosted Ferro v0.2.0 language, stdlib, and performance-test pitfalls to avoid when writing .ferro code. |
| `rules/stacks/lockfile-and-contracts.md` | `glob` | `**/plugger*.lock`, `**/contracts/**` | — | Schema, SHA-256 digest, link_flags allowlist, and additive contract versioning rules for plugger*.lock and contracts/**. |
| `rules/stacks/plugger.md` | `always` | — | — | Contract isolation, lockfile SHA-256, guarded kernel, and MCP boundary rules for ferro-plugger and provider repos. |
| `rules/stacks/plugin-manifests.md` | `glob` | `plugin/**/plugin.json`, `.github/workflows/*.yml` | — | Keeps multi-harness plugin manifests in version lockstep and enforces thin, checksum-pinned Ferro CI workflows. |
| `rules/stacks/provider-ffi-safety.md` | `glob` | `providers/**/*.ferro` | — | FFI isolation, ABI safety, macOS window bootstrap, and SHA-256 lockfile checklist when editing OS providers under providers/**/*.ferro. |
| `rules/stacks/ui.md` | `always` | — | — | Atomic Design, @ferro/theme@2 WCAG AA/AAA theme TCK, pluggable UI seams, the Ferro Architect atomic audit, and Anti-AI-Slop invariants for Ferro UI libraries and apps. |
| `rules/workflows/cross-repo-handoff.md` | `on-demand` | — | locked | Structured template and checklist for handing off upstream or sibling repo work to a dedicated target-repo agent session. |
| `rules/workflows/design-with-ferro-designer.md` | `on-demand` | — | — | How an agent designs websites, desktop, mobile and other apps with Ferro Designer: source, design system, build, look, fix, record, push. |
| `rules/workflows/ferro-branding.md` | `on-demand` | — | — | Ferro visual identity: the cut-steel product marks, steel and crimson palette, type, voice, and WCAG AA/AAA theme rules. |
| `rules/workflows/gitflow-release.md` | `on-demand` | — | — | Step-by-step GitFlow and SemVer release checklist for cutting vX.Y.Z releases across Ferro repositories. |
| `rules/workflows/new-ferro-repo.md` | `on-demand` | — | — | Standard day-0 bootstrap checklist for creating a new segregated Ferro family repository. |

## Executable Policies Catalog

| File | Policy ID | Rules | Lock | Description |
| :--- | :--- | :--- | :--- | :--- |
| `policies/blood-oracle-readonly.json` | `blood-oracle-readonly` | 3 | locked | Deterministically blocks file writes or git removals targeting the read-only blood/ reference oracle in Helms-AI/ferro. |
| `policies/centralized-workflows-only.json` | `centralized-workflows-only` | 1 | locked | Deterministically blocks AI agents from writing bespoke GitHub Actions workflow files inside subscribed Ferro repositories. Workflow logic belongs centrally in Helms-AI/ferro-workflows. |
| `policies/ferro-git-safety.json` | `ferro-git-safety` | 5 | locked | Deterministically forbids git force-push, prompts on git reset --hard, and restricts git worktree add to ~/.worktrees/** across all Ferro repos. |

## Subscribe from a Project or Globally

```bash
rulebook hub subscribe --hub ferro-hub --packs base
rulebook hub subscribe --global --hub ferro-hub --packs base
```
