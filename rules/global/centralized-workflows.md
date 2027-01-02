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
- **Same file everywhere:** `ferro.yml` is an unchanged copy of `templates/ferro.yml` from the pinned `ferro-workflows` release. What differs between repositories goes in `ferro.product.json`: platforms, programs, tests and files that hold the version. The marketplace, rulebook hub and workflows repositories keep their own callers.
- **Exact version:** Pin a released `vX.Y.Z`. Never use the moving `@v1`, a branch, or a different version for one job. This is the only pin for tools: the compiler, `ferro-kit`, Xcode, Zig, Go and .NET come with it.
- **Update pins with `ferro-ctl`:** Run `ferro-ctl update` for one repository or `ferro-ctl fleet update` for all. Do not edit the version by hand.
- **Same build on your computer:** `ferro-kit check`, `ferro-kit test` and `ferro-kit build --preview` run what CI runs. Run `check` and `test` before you open a pull request.
- **No architecture tools in CI:** Workflows never download or run Ferro Architect. They read the `architecture` commit status that `ferro-ctl` records.
- **Change workflows centrally:** To modify CI, testing, release, or vendoring behavior, open a PR against `Helms-AI/ferro-workflows` instead of editing caller repositories.
