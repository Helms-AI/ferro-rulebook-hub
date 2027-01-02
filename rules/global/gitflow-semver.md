---
description: "Standardizes GitFlow branching, SemVer lockstep, worktree cleanup, and canonical Rulebook discipline across Ferro repos."
mode: always
priority: 50
locked: true
rationale: Keeps releases reproducible and multi-agent branches clean across the Ferro ecosystem.
---

# GitFlow, SemVer & Worktree Hygiene

- **GitFlow branches:** `main` holds production releases only (tagged `vX.Y.Z`); `develop` is the integration branch for `feat/*`, `fix/*`, `perf/*`, and `refactor/*` PRs; cut `release/vX.Y.Z` to merge into `main` and back-merge into `develop`. Never force-push protected branches. Default branch is `main`.
- **Main-only exceptions:** `ferro-marketplace`, `ferro-rulebook-hub`, and `ferro-workflows` have no `develop`; they publish from `main` and have no preview build.
- **Previews and releases:** A preview can come from any branch, and its name ends in `Preview`. It uses `X.Y.Z-preview[.<branch>].<n>+g<sha>` and its own bundle ID and data. A normal release comes only from `main`.
- **SemVer & Conventional Commits:** Keep `VERSION`, code version constants, and `CHANGELOG.md` in strict lockstep (`feat:` minor, `fix:`/`perf:` patch, `feat!:`/`BREAKING CHANGE:` major).
- **Canonical worktrees:** Create worktrees only at `~/.worktrees/<repo-name>/<slug>` and immediately remove/prune them plus merged local branches after merge.
- **Rulebook source of truth:** Never hand-edit generated `AGENTS.md`, `CLAUDE.md`, `.claude/rules/`, or `.agents/rules/`; edit canonical `.rules/` or `ferro-hub` and run Rulebook sync.
