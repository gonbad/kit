# `fast` Pace Step Blueprints (Lean, Zero Boilerplate)

Reaches a working `v1` quickly and refines through real usage to a **Minimum Lovable Product (MLP)** — while keeping all 3 Safety Guardrails active.

## Step: `triage`
Classify the goal or change request into one of two lanes:
- **Direct-Build Lane:** Go straight to build when ALL hold: (1) zero open `COMMENT:`/`نظر:` markers, (2) zero blocking ambiguity or active `⚠️ Concern`, (3) zero unapproved external/irreversible actions.
- **Review-Round Lane:** Otherwise open a brief `NN-analysis-<slug>.md` (1 question per `Q#`, full `?`, 1-line **Why it matters**), converge on `done`, then build.

## Step: `build` *(re-runnable, `fresh_session: true`)*
1. Ensure the target path and concise brief exist in `docs/living/deliverables.md` (draft minimally if unambiguous).
2. Run a 5-point ignore-file check before writing app code: (a) stack-aware `.gitignore` covers build/dependency caches and local DBs, (b) `.dockerignore` excludes `.git`, `.env*`, and `docs/secrets/` when containerized, (c) `.env.example` exists with placeholders only, (d) real `.env*` files are git-ignored, (e) `git check-ignore` passes before first commit.
3. Open/resume an on-disk Build Journal synced to `Active input:` in `docs/living/status.md` for non-trivial changes.
4. Build cleanly under root `deliverables/` (if `design` is active, only after user-approved visual previews).
5. Run the **blind Fresh-Eyes Clean-Room Semantic Audit** + agreed smoke/test checks *(Requirements Convergence Check is optional on `fast` pace)*.
6. Write build report, freeze journal, clear `Active input: none`, update `config.md` + Progress Rail, commit (`Source: assistant`), and hand off with 3 options.

## Step: `graduate` *(optional)*
Distill a matured prototype into secret-free `docs/handoff.md` using [handoff-schema.md](handoff-schema.md).
