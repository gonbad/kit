---
id: design
name: "Visual Design & Pre-Code Preview Gate"
category: design
default: false
summary: "Explicit pre-code visual-preview guarantee across every UI surface + 3 visual design routes + your own option (Route D) + HTML Ground Truth & single-clock motion."
requires: []
conflicts: []
steps: ["design"]
---

# Visual Design & Pre-Code Preview Gate

Guarantees you **see and approve real interactive HTML/CSS/SVG or image previews of every user-facing screen before any app implementation code is written**, then establishes approved HTML as the structural master during coding.

## 1. When to Suggest / When NOT to Suggest

- **Suggest:** Web apps, desktop client UIs, admin panels, mobile UIs, landing pages, slide decks, or SVG/motion pieces.
- **Do NOT suggest:** CLI tools, headless backend services, data migrations, or pure Markdown docs.

## 2. `03-roadmap` Questions & Settings *(asked once accepted; plain language)*

- **Surfaces to preview:** Confirm **every** UI surface covered (e.g., both Desktop Client and Web Admin Panel).
- **Design route:**
  - **Route A — Claude Design handoff**
  - **Route B — Local installed design skills** *(only audited/approved skills from `security-skills` or user-supplied local tools)*
  - **Route C — Free Claude web handoff** *(cost-saving copy-paste prompt pack)*
  - **Route D — Your own design tool, API, or MCP** *(e.g., Figma export, v0, custom UI workflow — honoring the same pre-code visual-preview guarantee)*
- **Return folder:** `deliverables/design/` *(default)* or `design-refs/`.
- **Motion / SVG animation needed?** `yes` / `no`.

## 3. Pre-Code Preview Guarantee (Explicit User Promise)

> **No UI implementation code is written in `build` until you have opened, inspected, and approved interactive HTML/CSS/SVG or image previews for every chosen surface inside your configured return folder (default `deliverables/design/`).**

## 4. Contributed Steps (`docs/steps/<NN>-<slug>.md`)

- **`design`:** Collect 3 distinct visual directions → iterate to confirm visual system → approve screen-by-screen interactive previews across **every** surface → verify return folder before any UI build step starts.

## 5. Companion Guides

- [prompt-handoff.md](prompt-handoff.md) — Route A / B / C / D workflows and prompt-pack checklists.
- [html-ground-truth.md](html-ground-truth.md) — Verbatim transcription, inline SVG, single-clock motion, localized text layers, visual checks.

## 6. Composition Hooks, Risks & Workarounds

- Placed **strictly before** every UI build step.
- *Visual-drift risk:* Summarizing approved mockups into prose loses spacing, hierarchy, and micro-interactions; *workaround:* transcribe approved HTML/DOM/CSS/Tailwind/SVG directly into components.
