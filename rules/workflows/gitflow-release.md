---
description: "Step-by-step GitFlow and SemVer release checklist for cutting vX.Y.Z releases across Ferro repositories."
mode: on-demand
priority: 55
---

# GitFlow & SemVer Release Checklist (`vX.Y.Z`)

In a repository with `ferro.product.json`, use `ferro-ctl release`:

1. Run `ferro-ctl release`. It changes nothing. Show its plan to the person who decides.
2. After they agree, run `ferro-ctl release --plan ID`. It makes `release/vX.Y.Z`, updates every version and the changelog, and opens the pull request to `main`.
3. A person approves the merge to `main`. **That merge starts the release.** Do not tag, sign or upload by hand.
4. The pipeline builds, waits for approval to sign, signs, checks the files, publishes the GitHub Release, opens the marketplace pull request and merges `main` back into `develop`.

Nothing is signed until the repository has a `release` environment with the signing secrets. Agents never enter, read or ask for those values.

## Repositories without `ferro.product.json`

1. **Cut release branch:** Branch `release/vX.Y.Z` off a clean, up-to-date `develop` (or create canonical worktree `~/.worktrees/<repo>/release-vX.Y.Z`).
2. **Version lockstep:** Update `VERSION`, exported code version function (e.g., `pub fn ..._version() -> str`), plugin manifests (if present), and `CHANGELOG.md` in one commit following SemVer (`feat:` minor, `fix:`/`perf:` patch, `feat!:`/`BREAKING CHANGE:` major, or minor while the version is below 1.0; only a person chooses 1.0.0).
3. **Run full verification gates:**
   - `node .rules/sync.mjs --check`
   - `ferro check --json .` and `ferro test .`
   - Repo-specific gates (`ferro ratchet --metric == 0` / `real-app-ratchet == 0` / 3-stage `stage2.ll == stage3.ll` for `Helms-AI/ferro`; `plugger_governance` + `plugger_verify` for `ferro-plugger`, requested from the running Ferro Architect app over MCP).
   - For UI repositories, `plugger_audit_atomic` and `plugger_audit_ui` from Ferro Architect.
4. **Merge to `main` & tag:** Open PR `release/vX.Y.Z` → `main`, wait for required CI green, merge with `--merge` (never squash or force-push), tag `vX.Y.Z` on `main`, and publish the GitHub Release with changelog notes and `SHA256SUMS.txt` artifacts.
5. **Back-merge & clean up:** Merge `main` back into `develop` via PR so `develop` contains the release commit, delete `release/vX.Y.Z`, and remove/prune any release worktree.
