# ferro-hub (Rulebook Hub)

Centralized Rulebook hub for the Ferro family of repositories (ferro, ferro-plugger, ferro-ui, ferro-harness-detection, ferro-acp, ferro-desktop, ferro-capture).

## Required Packs

Always applied whenever this hub is used: `base`

## Packs

- **`base`** **[required]** — Baseline shared rules for any repository (1 local rules)

## Rules Catalog

| Rule | Mode | Paths | Policy | Description |
| :--- | :--- | :--- | :--- | :--- |
| `rules/global/core.md` | `always` | — | — | Shared baseline engineering invariants across repositories |

## Subscribe from a Project or Globally

```bash
rulebook hub subscribe --hub ferro-hub --packs base
rulebook hub subscribe --global --hub ferro-hub --packs base
```
