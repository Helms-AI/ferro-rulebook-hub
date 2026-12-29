---
description: "FFI isolation, ABI safety, macOS window bootstrap, and SHA-256 lockfile checklist when editing OS providers under providers/**/*.ferro."
mode: glob
paths:
  - "providers/**/*.ferro"
priority: 65
---

# OS Provider FFI Safety Checklist (`providers/**/*.ferro`)

Apply this checklist on every edit under `providers/**/*.ferro` to preserve OS isolation, ABI safety, and lockfile integrity.

- **OS Symbol Isolation (`G003`):** Never reference another OS's symbols (`objc_msgSend`, `objc_getClass`, `webkit_web_view_new`, `gtk_window_*`, `CreateWindowExA`, `CreateCoreWebView2EnvironmentWithOptions`, `dom_*`) outside the owning `providers/<os>/` directory.
- **ABI & Memory Safety:** Null-check every returned `Ptr`, pass NUL-terminated UTF-8 buffers cleanly, free owned allocations on every exit path, and map native failures to typed `Result` or explicit error codes (never silent fallback or unchecked UB).
- **GUI Bootstrap Order:** On macOS (`AppKit` / `WKWebView` / `SwiftUI`), initialize `NSApplication.sharedApplication`, call `setActivationPolicy:(0)` and `finishLaunching` BEFORE creating windows or webviews, then call `center` + `orderFrontRegardless` + `activate` so windows never launch invisible or behind other apps.
- **Lockfile & Matrix Gate (`G004`):** Recompute FIPS 180-4 SHA-256 digests in every referencing `plugger*.lock`, keep `link_flags` strictly allowlisted, and verify with `./target/release/ferro-architect governance --json` and `./target/release/ferro-architect verify --json`.
