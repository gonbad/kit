---
id: meta-instance
name: "Meta-Instance Lifecycle (الگوی متاکیت و مصداق‌ها)"
category: lifecycle
default: false
summary: "Repeatable workflow producing a hybrid Instance Kit spawning sibling ../instances/<slug>/ workspaces under a pre-opened Minor cycle."
requires: []
conflicts: []
steps: ["rules", "pipeline", "build-kit", "new-instance", "evolve"]
---

# Meta-Instance Lifecycle (`الگوی متاکیت و مصداق‌ها`)

Turns a repeatable multi-step task into one versioned hybrid **`Instance Kit`** (`deliverables/instance-kit/`) that spawns clean, direct-start sibling **`Instance`** workspaces (`../instances/<slug>/`) and evolves from real-run feedback.

## 1. When to Suggest / When NOT to Suggest

- **Suggest:** Recurring workflows executed repeatedly across independent inputs (client upgrades, media/voice conversions, book translations, recurring audits) where checklists, helper scripts, tests, and models co-evolve together.
- **Do NOT suggest:** One-off single-deliverable projects that will not spawn repeat instances.

## 2. `/step 03-roadmap` Questions & Settings *(asked only after accepted)*

- **Instance versioning cycle:** **`pre-opened Minor version`** *(default — open `v1.X` before spawning `../instances/<slug>/` with pre-filled `input/`, converging feedback inside that same open Minor version; honestly noted as `[full return trip still under live validation]`)* vs. **classic post-instance `/evolve`**.
- **Binary asset portability:** **`Smart Hybrid`** *(default — immutable versioned filenames + relative symlink on same filesystem)* vs. **`Full Copy`** *(verify SHA-256)*.
- **Default Instance root:** `../instances/<slug>/` *(overridable per call — or your own chosen layout/storage folder)*.

## 3. Contributed Steps (`docs/steps/<NN>-<slug>.md`)

- **`rules`:** Compile domain Master Rules / Checklist (`docs/living/rules.md`).
- **`pipeline`:** Split Instance steps using the **Two-Boundary Step Rule** (Human Verification Gate or Model/Execution-Mode Switch) + 5-host collision watchlist.
- **`build-kit`:** Assemble clean-room hybrid `deliverables/instance-kit/` (4-host mirrors, direct-start with no onboarding command, baked-in languages/profile, `assets/`).
- **`new-instance`:** Stamp and spawn `../instances/<slug>/` (with sandbox shell fallback script if host blocks writes outside repo root).
- **`evolve`:** Triage secret-free `docs/instance-feedback.md` across 4 layers and release the next `Instance Kit` version.

## 4. Living Docs & Project Paths Created

- `docs/living/rules.md`, `docs/living/pipeline.md`, `docs/living/instance-kit.md`, `docs/living/instances.md`.
- `deliverables/instance-kit/` (hybrid shell + `assets/{rules.md,tests/,tools/,manifest.json,binaries/}`).
- Sibling `../instances/<slug>/` (separate standalone workspace per run).

## 5. Companion Guides *(read only once activated)*

- [instance-kit-blueprint.md](instance-kit-blueprint.md) — Folder layout, 5 invariants, 33-name collision watchlist, feedback schema.
- [instance-lifecycle.md](instance-lifecycle.md) — Pre-opened Minor cycle default, Smart Hybrid binary symlinks, sandbox fallback, 4-layer `/evolve`.
- [examples.md](examples.md) — 4 sanitized domain archetypes.

## 6. Composition Hooks, Risks & Workarounds

- Combines smoothly with `bulk-free-ai`, `layered-pipeline`, and `colab` when instances rely on chunked offloading or remote GPUs.
- *Cross-filesystem / symlink risk:* Relative symlinks break if an Instance folder is zipped or moved to another machine; *recommended workaround:* select **Full Copy** mode when portability beats disk savings.
