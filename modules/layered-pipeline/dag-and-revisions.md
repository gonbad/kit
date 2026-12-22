# Adaptive DAG Registry & Revision Protocol

Treat the layer DAG as a **living working hypothesis**, never a rigid waterfall contract. Every rule below is a customizable default.

## 1. Live Layer Registry Schema (`docs/layers/README.md`)

```markdown
| Layer ID | Output Path & Format | Executor | Upstream Inputs | Single Responsibility | Verification Gate | Status | Read Policy | Git Policy |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `L0` | `docs/layers/00-inventory/manifest.json` | `code` | source inputs | Deterministic inventory & hashes | 100% input count match | `verified` | `read` | `tracked` |
| `L1` | `layers/01-extracted/` (audio/data) | `external-gpu` | `L0` | Heavy transform outside `docs/` | Sample check + SHA-256 | `in-progress` | `read` | `git-ignored (manifest tracked)` |
```

- Keep **doc/analysis artifacts** (`.md`, compact `.json`/`.jsonl` specs, checklists) inside `docs/layers/<NN-name>/`.
- Keep **non-doc artifacts** (`.pth`/`.index`, datasets, audio/video stems, code, caches, bulky intermediates) **outside `docs/`** in `layers/<NN-name>/` (or project-natural folders like `models/`, `data/`, `deliverables/`).

## 2. Five Heterogeneous Executor Types

Mix freely inside one DAG:
1. **`code`** — Deterministic script (fast, reproducible, zero LLM cost).
2. **`strong-ai`** — High-reasoning AI (design, synthesis, conflict resolution, stratified sample audits).
3. **`bulk-free-ai`** — Scripted free/low-cost AI loop *(pair with `bulk-free-ai` module)*.
4. **`human`** — Human judgment, listening, visual inspection, labeling, or acceptance gate.
5. **`external-gpu`** — Cloud GPU/TPU runtime *(pair with `colab` module; include pre-upload sanitization and `try/finally colab stop`)*.

## 3. Layer Statuses & Read Policy

| Status | Meaning | Default Read Policy |
| :--- | :--- | :--- |
| `planned` | Defined in DAG; not yet started. | — |
| `in-progress` | Active execution (use Build Journal for long runs). | `owner only` |
| `verified` | Output passed its measurable verification gate. | `read` |
| `active (frozen)` | Baseline snapshot locked while downstream runs. | `read-only` |
| `failed-archived` | Attempt failed review or was superseded; preserved untouched for audit. | **`do not read unless explicitly instructed`** |
| `experimental-ab` | Parallel candidate branch competing against baseline. | `explicit branch only` |

## 4. Verification Gates & Two-Way Completeness Proof

- Define one measurable pass criterion before running each layer (schema check, row/item count, test suite, human rubric, or audio/visual spot check).
- Where zero silent drops matter (extraction, migration, diff/audit pipelines), add a deterministic **two-way completeness proof**: assert `raw_universe \ covered_union == ∅` (and flag unexpected extra outputs).
- When downstream layers share concepts/labels, maintain a lightweight **shared spine schema** evolving through backward-compatible additions.

## 5. Mid-Project Pivot, Split & A/B Branch Protocol

Anytime a layer fails review or reveals a better design:
1. Open a brief numbered revision note/analysis round inside `docs/versions/` explaining the discovery.
2. Mark replaced outputs `failed-archived` (never silently overwrite prior evidence) and set their Read Policy to *"do not read unless explicitly instructed"*.
3. Insert, split, merge, reorder, or fork an **`experimental-ab`** branch (baseline vs. candidate with an objective winning metric before picking the winner).
4. Mark **only downstream dependent layers** `stale` / `planned` while preserving unaffected `verified` upstream layers untouched.
