# HTML Ground Truth & Animation Contract

Approved interactive HTML/CSS/SVG variant sheets serve as the **exact structural master** — never discarded for text-only style notes.

## 1. Ground-Truth Transcription Rules

- **Transcribe DOM/CSS/Tailwind/SVG verbatim:** Copy approved layout geometry, spacing scale, typography hierarchy, CSS custom properties, color tokens, and inline SVGs directly into production components during `build` (adapting only data bindings and framework syntax).
- **Prefer inline `<svg>` over `<object>` wrappers:** Wrapping SVGs inside `<object>` or `<img>` blocks joint CSS/JS transforms, theme variables, and synchronized animations.
- **Exact text in controlled layers:** Keep localized copy, brand names, dates, numbers, and prices in real HTML/SVG text layers (never baked into generated raster images) so RTL direction, font metrics, and edits stay exact.
- **Interactive state coverage:** Match empty, loading, error, active, disabled, and mobile/desktop breakpoints across every approved surface.

## 2. Single-Clock Animation Contract *(When Motion Is Active)*

- Drive animated states, transitions, and keyframes from **one controllable composition clock** (`t` in seconds or frame index) rather than scattered timers or `Date.now()`.
- Guarantees deterministic pause, seek, scrubber review, and frame-exact export with zero desync.

## 3. Verification vs. Owner Acceptance

- Separate **technical visual check** (layout, overflow, missing assets, RTL direction — forward points left, closed carets point left, expanded carets point down — side-by-side against approved HTML) from **owner aesthetic acceptance**.
- Run screenshot/browser renders only when explicitly agreed in `docs/living/deliverables.md`.
