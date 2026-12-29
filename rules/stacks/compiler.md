---
description: "Compiler-specific self-hosting, ratchet, blood oracle, and cross-target invariants for Helms-AI/ferro."
mode: always
priority: 60
locked: false
---

# Ferro Compiler & Runtime Invariants

- **Exact 0-byte self-hosting fixed point:** Every compiler/runtime change MUST pass 3-stage bootstrap (`stage1 -> stage2 -> stage3`) with `cmp -s stage2.ll stage3.ll` showing 0 bytes difference before merging.
- **Zero-regression ratchets:** `ferro ratchet --metric` MUST equal `0`, `ferro real-app-ratchet --metric` MUST equal `0` (24/24), and `git rev-parse HEAD:blood == git rev-parse upstream-blood^{tree}` MUST hold on every commit.
- **Binary & IR discipline:** Preserve Mach-O page budgets (`compiler_kb`) and 0-byte default macOS app IR parity when adding optional or cross-target features; verify Linux ELF64, Windows COFF, and freestanding `wasm32` targets have zero cross-OS symbol bleed.
