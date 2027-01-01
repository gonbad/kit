# Kit

Kit version: 2.0.0

A zero-install, pure-Markdown workspace template for AI coding agents (**Claude Code**, **Codex CLI / Desktop**, **OpenCode**, and **Antigravity**) that adapts automatically to beginners and experienced builders alike. All core rules live directly in `CLAUDE.md` (with byte-identical copies in `AGENTS.md` and `GEMINI.md`), and all preferences, languages, advisor depth, and learned lessons live in `docs/living/preferences.md`.

## Quick Start

1. Open this folder in your AI coding assistant and run:
   ```text
   /step 01-language
   ```
   *(Optional shortcut: `/step 01 en en` or `/step 01 fa fa`.)*
2. Follow the **3 starter steps** (plain language, zero jargon required):
   - **`01-language`** — pick your chat and document languages and initialize local Git (automatic install attempt if missing).
   - **`02-idea`** — share your high-level idea and any imported folders or reference samples (`imports/`).
   - **`03-roadmap`** — confirm a compact default plan (~4–5 extra steps, or expand into separate spec steps if you prefer), check optional online backup and missing tools, and generate your tailored steps (`04-…`, `05-…`, …).
3. Move forward one step at a time with **`/step`** — or run **`/in-the-name-of-god`** at session start or after switching models to make sure the rules and latest file are loaded.
4. Report bugs or changes anytime right inside chat with **`/issue [version] <description>`**, or close a completed version and open the next one with **`/new-version [major | minor | <description>]`**.

Open `docs/` in **Obsidian** anytime for a clean visual view of your living documents, steps, and version history.

## Four Commands

| Command | Purpose |
| :--- | :--- |
| `/in-the-name-of-god` | Reminder command: load `CLAUDE.md` (when not already loaded this turn), read `docs/living/preferences.md` + mandated/relevant living docs, open the latest version file, and continue. |
| `/issue [version] <description>` | Report a bug or issue in chat; opens/uses the named version folder if given, or appends a numbered issue doc to the current version otherwise. |
| `/step [number \| slug]` | Resume the active/next step, show the plain-language roadmap table, or jump straight to a step (`docs/steps/<NN>-<slug>.md`). |
| `/new-version [major \| minor \| <description>]` | Close the active version (preflight, lessons curation, consistency check, agreed checks) and open the next Minor or Major version folder. |

## What Makes `Kit` Different

- **One workspace for many workflows:** Quick prototypes, spec-first products, multi-component apps, interactive visual previews before coding, repeatable software + MCP workflows, bulk offloading, layered pipelines, cloud GPU notebooks, restricted-network access (only when needed), unified deployment (single server, Kubernetes, or your own platform/API/MCP), and product reality checks — activated quietly when your goal calls for them.
- **Self-contained rules, minimal chat:** The complete constitution lives right inside `CLAUDE.md` / `AGENTS.md` / `GEMINI.md`; detailed analysis stays in numbered files inside `docs/versions/`, keeping chat replies brief with clear clickable links and next actions.
- **Pre-reviewed skills with zero local re-scan:** Catalogued skills are ready to use after your explicit `"yes"` without wasting time re-scanning them on your computer; only brand-new unlisted skills undergo security review.
- **Beginner-first, expert-ready:** Plain language by default, concise *"About this step"* intros, open *"your own option"* choices, and technical details shown only where you mark yourself comfortable.

## Kit Family Repositories

- **`Kit` (this repo, private):** `https://github.com/gonbad/kit`
- **`Light Kit` (public, minimal companion):** `https://github.com/gonbad/light-kit`
- **Other repos *(deprecated)*:**
  - `https://github.com/gonbad/base-kit` *(deprecated)*
  - `https://github.com/gonbad/general-kit` *(deprecated)*
  - `https://github.com/gonbad/meta-kit` *(deprecated)*
  - `https://github.com/gonbad/quick-kit` *(deprecated)*
  - `https://github.com/gonbad/kit-maker` *(deprecated)*

## Privacy

Keep secrets, API keys, tokens, proxy passwords, local cluster packs, imported references, and personal reference books strictly out of Git (`.gitignore` covers `**/secrets/`, `.env*`, `kubeconfig*`, `packs/`, `/imports/*`, and `/modules/product-discovery/books/*`).
