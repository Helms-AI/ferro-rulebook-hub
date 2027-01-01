---
description: "Ferro visual identity: the cut-steel product marks, steel and crimson palette, type, voice, and WCAG AA/AAA theme rules."
mode: on-demand
priority: 68
---

# Ferro Visual Identity, Palette & Iconography

Apply this guide whenever designing, theming, or branding a Ferro UI surface, website or application.

- **Idea:** Every mark is one solid steel shape with one piece cut loose and still hot. The steel is the product; the hot piece is what it does.
- **Product marks:** Draw on a 64-unit grid with 3-unit gaps, and shear free ends at one slope (14 across by 6). Use one crimson piece in each mark. A mark must read at 16 pixels before it gets any material. Keep marks in Ferro Designer's Brand area and export them with `brand_export`; never redraw one by hand.
- **Palette:** Dark canvas `#0b0d12`, surface `#131720`, raised `#1c212e`, border `#3e4860`, ink `#f1f5f9`, muted `#a1adbf`. Light canvas `#f1f5f9`, surface `#ffffff`, border `#94a3b8`, ink `#0f172a`, muted `#475569`. Crimson is `#dc2626` on dark and `#b91c1c` on light. Apps inherit these through `@ferro/theme`.
- **Crimson means hot:** Use it for the loose piece, the main action and the active state. Never use it as decoration or for a second action.
- **Type:** Syne for display, IBM Plex Mono for code and paths, and the system sans for text and controls.
- **Voice:** Plain, exact and calm. Say what the product does, with a number from its source when there is one.
- **Icons in the interface:** Use `@ferro/icons@1` vector primitives. Never ship blank frames, raw filenames or off-palette glyphs.
- **Verification:** Every theme or `ThemePatch` MUST pass `run_theme_tck` (`>= 4.5:1` WCAG AA contrast; `>= 7:1` for `HighContrast`) and `UiAuditVisitor` (`A001`–`A009`).
