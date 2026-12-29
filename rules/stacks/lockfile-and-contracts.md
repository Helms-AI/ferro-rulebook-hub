---
description: "Schema, SHA-256 digest, link_flags allowlist, and additive contract versioning rules for plugger*.lock and contracts/**."
mode: glob
paths:
  - "**/plugger*.lock"
  - "**/contracts/**"
priority: 62
---

# Lockfile Integrity & Contract Versioning (`**/plugger*.lock`, `**/contracts/**`)

Apply this checklist whenever modifying lockfiles or versioned contract definitions.

- **Lockfile schema & SHA-256 (`G004`):** Keep `schema_version: 1` and recompute FIPS 180-4 SHA-256 digests in every referencing `plugger*.lock` whenever `src/plugger/` or `providers/` changes.
- **Allowlisted `link_flags`:** Permit only explicitly allowlisted linker flags (e.g., `-framework`, `-l`, `-Wl,...`) with zero shell metacharacters.
- **Additive contract evolution:** Version contracts as `@ferro/<domain>@<major>` (e.g., `@ferro/shell@1`). Within a major version, changes MUST be strictly additive; introduce `@2` for breaking changes.
- **Verification:** Run `./target/release/ferro-architect governance --json` and `./target/release/ferro-architect verify --json` after every lockfile or contract edit.
