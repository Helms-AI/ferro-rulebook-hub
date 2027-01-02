---
description: "Requires all Ferro repositories to use only a thin .github/workflows/ferro.yml caller pinned to one released Helms-AI/ferro-workflows version."
mode: always
priority: 60
locked: true
rationale: Eliminates per-repo workflow drift and enforces uniform CI, policy checks, and automated marketplace vendoring across the Ferro ecosystem.
---

# Centralized Ferro GitHub Workflows

- **One workflow file only:** Every Ferro repository may contain only `.github/workflows/ferro.yml`. Do not create additional workflow files under `.github/workflows/`.
- **Thin caller only:** `.github/workflows/ferro.yml` must only delegate jobs via `uses: Helms-AI/ferro-workflows/.github/workflows/ferro-*.yml@vX.Y.Z` with declarative `with:` inputs and `secrets: inherit`. Zero inline `steps:` or `run:` blocks.
- **Exact version:** Pin a released `vX.Y.Z`. Never use the moving `@v1`, a branch, or a different version for one job.
- **No architecture tools in CI:** Workflows never download or run Ferro Architect. They read the `architecture` commit status that `ferro-ctl` records.
- **Change workflows centrally:** To modify CI, testing, release, or vendoring behavior, open a PR against `Helms-AI/ferro-workflows` instead of editing caller repositories.
