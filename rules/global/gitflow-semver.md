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
- **Platforms:** List each platform in `ferro.product.json` with its status: `"platforms": { "macos-arm64": "ready", "windows-x86_64": "in-progress" }`. The names are `macos-arm64`, `linux-x86_64`, `linux-aarch64` and `windows-x86_64`. CI builds and starts both kinds, but only `ready` ones must pass and are released. Mark a platform `ready` only after its CI run passes and its main features work there. Leave out a platform that does not build yet. Never claim a platform in a launcher, README or site unless it is `ready`.
- **SemVer & Conventional Commits:** Keep `VERSION`, code version constants, and `CHANGELOG.md` in strict lockstep (`feat:` minor, `fix:`/`perf:` patch, `feat!:`/`BREAKING CHANGE:` major, or minor while the version is below 1.0; only a person chooses 1.0.0).
- **Version in every output:** The build writes the full version into everything a repository produces, and the build fails if one is missing or differs from `VERSION`. Show it where people look: the About window in apps, `--version` in programs, the status or help view in terminal apps, `serverInfo` in MCP servers, a version constant in libraries, the manifest in plugins, and the footer in sites. If an output has no place to show it, keep it in the file's metadata or name. Never type a version by hand in any of these.
- **Canonical worktrees:** Create worktrees only at `~/.worktrees/<repo-name>/<slug>` and immediately remove/prune them plus merged local branches after merge.
- **Rulebook source of truth:** Never hand-edit generated `AGENTS.md`, `CLAUDE.md`, `.claude/rules/`, or `.agents/rules/`; edit canonical `.rules/` or `ferro-hub` and run Rulebook sync.
