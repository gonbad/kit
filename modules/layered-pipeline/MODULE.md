---
id: layered-pipeline
name: "Layered Pipeline (کار لایه‌لایه)"
category: execution
default: false
summary: "Flexible, revisable DAG of single-responsibility layers across 5 executor types with doc vs. non-doc paths and failed-archived read policy."
requires: []
conflicts: []
steps: ["layers-plan", "layer-run"]
---

# Layered Pipeline (`کار لایه‌لایه`)

Structures complex, uncertain, or multi-stage work as a **flexible, revisable DAG** of single-responsibility layers so every stage produces durable disk artifacts, passes an explicit verification gate, and runs cleanly in fresh sessions.

## 1. When to Suggest / When NOT to Suggest

- **Suggest:** First-time or uncertain data/code/forensic/curriculum/media/ML projects with dependent intermediate representations needing auditability, A/B experimentation, fresh-session resumption, and safe mid-project pivots.
- **Do NOT suggest:** Small one-shot utilities, simple bug fixes, or minimal `pacing: fast` prototypes.

## 2. `/step 03-roadmap` Questions & Settings *(asked only after accepted)*

- **DAG Registry location:** `docs/layers/README.md` *(default; customizable, e.g., `docs/raw/layers/README.md`)*.
- **Non-doc artifact root:** `layers/<NN-name>/` *(default outside `docs/`; or project-natural `data/`, `models/`, `deliverables/`)*.
- **Optional shared spine schema?** `yes` / `no` *(add backward-compatible shared IDs/labels when layers share concepts)*.
- **Include two-way completeness proof?** `yes` / `no` *(useful for extraction/audit/ETL pipelines)*.

## 3. Contributed Steps (`docs/steps/<NN>-<slug>.md`)

- **`layers-plan`:** Design the initial layer DAG — or revise it anytime mid-project (insert, split, reorder, add A/B branches, archive failed outputs, invalidate downstream only).
- **`layer-run [id]`:** Execute the next ready (or named) layer using its assigned executor, verify its gate, update the Registry status & read policy, and sync `docs/living/config.md` + Progress Rail.

## 4. Living Docs & Project Paths Created

- **`docs/layers/README.md`** — Live DAG Registry (Obsidian-friendly).
- **`docs/layers/<NN-name>/`** — **Doc/analysis layer artifacts** (`.md`, lightweight `.json`/`.jsonl` specs, checklists).
- **`layers/<NN-name>/`** *(outside `docs/`)* — **Non-doc artifacts** (`.pth`/`.index` models, datasets, audio stems, code, caches, bulky intermediates). Track lightweight manifests; git-ignore heavy binaries appropriately.

## 5. Companion Guides *(read only once activated)*

- [dag-and-revisions.md](dag-and-revisions.md) — Live Registry schema, 5 executor types, `failed-archived` read policy, adaptive pivot/A-B rules.
- [examples.md](examples.md) — 4 sanitized cross-domain DAG sketches.

## 6. Composition Hooks, Risks & Workarounds

- Assigns `bulk-free-ai` executor cleanly to the `bulk-free-ai` module and `external-gpu` executor cleanly to the `colab` module (adding a pre-upload sanitization check and guaranteed VM teardown).
- *Context pollution risk:* Reading old failed layer drafts silently corrupts fresh-session reasoning; *recommended workaround:* archive superseded layers in place as `failed-archived` with explicit read policy *"do not read unless explicitly instructed"*.
