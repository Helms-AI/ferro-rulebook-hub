---
description: "Ferro visual identity: the cut-steel product marks, the crew of characters, steel and crimson palette, type, voice, and WCAG AA/AAA theme rules."
mode: on-demand
priority: 68
---

# Ferro Visual Identity, Palette & Iconography

Apply this guide whenever designing, theming, or branding a Ferro UI surface, website or application.

- **Idea:** Every mark is one solid steel shape with one piece cut loose and still hot. The steel is the product; the hot piece is what it does.
- **Product marks:** Draw on a 64-unit grid with 3-unit gaps, and shear free ends at one slope (14 across by 6). Use one crimson piece in each mark. A mark must read at 16 pixels before it gets any material. Keep marks in Ferro Designer's Brand area and export them with `brand_export`; never redraw one by hand.
- **Crew:** Every product has one character, and its mark is the head. See "The crew" below.
- **Palette:** Dark canvas `#0b0d12`, surface `#131720`, raised `#1c212e`, border `#3e4860`, ink `#f1f5f9`, muted `#a1adbf`. Light canvas `#f1f5f9`, surface `#ffffff`, border `#94a3b8`, ink `#0f172a`, muted `#475569`. Crimson is `#dc2626` on dark and `#b91c1c` on light. Apps inherit these through `@ferro/theme`.
- **Night palette for crew pages:** Page `#01040c`, canvas `#05070f`, surface `#0e1422`, raised `#182135`. Light sections and documentation keep the light values above, and each light section sets its own background.
- **Crimson means hot:** Use it for the loose piece, the main action and the active state. Never use it as decoration or for a second action.
- **Type:** Syne for display, IBM Plex Mono for code and paths, and the system sans for text and controls.
- **Voice:** Plain, exact and calm. Say what the product does, with a number from its source when there is one.
- **Icons in the interface:** Use `@ferro/icons@1` vector primitives. Never ship blank frames, raw filenames or off-palette glyphs.
- **Verification:** Every theme or `ThemePatch` MUST pass `run_theme_tck` (`>= 4.5:1` WCAG AA contrast; `>= 7:1` for `HighContrast`) and `UiAuditVisitor` (`A001`–`A009`).

## The crew

- **Look:** The head is the product's mark in thick brushed steel, with one glowing crimson piece and two short, upright, warm-white eyes. The body is small and sturdy: graphite work jacket with a crimson zip pull, dark gloves, steel-toed boots. No mouth, no text, no other logos and no weapons.
- **Place:** A work room at night: near-black blue, cyan light, and crimson only where something is hot or refused.
- **Job:** The character does what the product does, and its work answers the visitor. The guard stops a bad file, or the vault opens for a service. Never add a character that only decorates.
- **One head for each product:** Use the saved characters in Ferro Designer's Brand area (`brand_get`) and name them in `forge_image_generate`. Never invent a head, and never put one product's head on another product's page.
- **Visiting agents:** Show Claude, Codex, Gemini, Grok or Pi only where the product really supports them. They keep their own shape, with two eyes. Say in the footer that other names and logos belong to their owners. Never show Pilot, the Helms AI mascot.
- **States:** Make one base picture. Make each other state from it with one plain change, so that all states line up. Say each state in words too, never only by color.
- **Screens in pictures:** Generate them blank. Lay real text, forms and output over them.
