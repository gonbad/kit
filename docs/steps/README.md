# Project Steps (`docs/steps/`)

Every project starts with **3 fixed step files**:

1. **`01-language.md`** — Choose chat and document languages and initialize local Git (with automatic install attempt if missing).
2. **`02-idea.md`** — Share your high-level idea and any existing reference folders (`existing/` or local paths).
3. **`03-roadmap.md`** — Plain-language discovery and environment check that generates your tailored steps (`04-<slug>.md`, `05-<slug>.md`, …) and writes the canonical order into `docs/living/config.md`.

Run **`/step`** anytime to continue where you left off (same session or fresh session), or **`/step <number>`** / **`/step <slug>`** to jump straight to one step.

**Single-order rule:** `docs/living/config.md` is canonical for step order and completion status. If you manually add, rename, or remove a file here, `/step` detects the drift and offers to sync `docs/living/config.md` cleanly.
