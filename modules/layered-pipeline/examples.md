# Cross-Domain Layered Pipeline Sketches

Four sanitized DAG examples illustrating mixed executors and doc vs. non-doc output paths.

## 1. Repository Fork / Diff Analysis
- `L0` (`code`, `docs/layers/00-inventory/`): File tree, commit delta stats, static asset summaries.
- `L1` (`bulk-free-ai`, `docs/layers/01-module-notes/`): Chunked per-module diff summaries + JSON findings.
- `L2` (`code`, `docs/layers/02-coverage/`): Two-way completeness sweep (`raw_files \ summarized == ∅`).
- `L3` (`strong-ai`, `docs/layers/03-architecture/`): Cross-module risk synthesis & upgrade plan.
- `L4` (`human`, `docs/layers/04-decisions/`): Accept/reject/defer triage using human-language labels guide.

## 2. Structured Corpus → Question Bank & Curriculum
- `L0` (`code`, `layers/00-raw-normalized/`): Deterministic cleaning, IDs, encoding/dedup normalization.
- `L1` (`code`, `docs/layers/01-validation/`): Structural integrity & citation range checks.
- `L2` (`bulk-free-ai`, `docs/layers/02-draft-items/`): Candidate items with numeric `0..100` confidence.
- `L3` (`strong-ai`, `docs/layers/03-qa-sample/`): Stratified quality audit & rubric calibration.
- `L4` (`human`, `deliverables/curriculum/`): Final editorial review & publishable output.

## 3. Audio / Media Transformation Pipeline (`A/B` Experimentation)
- `L0` (`code`, `layers/00-sources/`): Probe codecs, duration, sample rates, SHA-256 manifest.
- `L1a` (`external-gpu`, `layers/01a-baseline/`, `active (frozen)`): Baseline separation/model output.
- `L1b` (`external-gpu`, `layers/01b-candidate/`, `experimental-ab`): Alternate model/hyperparameters on identical inputs.
- `L2` (`human`, `docs/layers/02-ab-listening/`): Blind A/B ear test rubric & winning-branch decision.
- `L3` (`code`, `deliverables/final-media/`): Final loudnorm/encode of winning branch + metadata.

## 4. Web App Specs-to-Build Pipeline
- `L0` (`strong-ai`, `docs/living/product/prd.md`): Scope, users, core flows.
- `L1` (`strong-ai`, `docs/living/product/data-model.md`): Plain-noun entities & invariants.
- `L2` (`human`, `deliverables/design/`): Approved interactive HTML/SVG variant sheets.
- `L3` (`strong-ai`, `deliverables/app/`): Clean-room implementation + Build Journal.
- `L4` (`code` + `human`, `docs/layers/04-acceptance/`): Automated tests + owner walkthrough (+ any optional audit configured in `docs/living/preferences.md`).
