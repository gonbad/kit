# `careful` Pace Step Blueprints

Top-down, spec-first workflow for multi-component, high-risk, or long-lived projects. Each step stops cleanly after converging its living doc.

## Step: `glossary`
Align shared domain terms (`Term (EN)` | `Term (Audience / FA)` | `Meaning`) in `docs/living/glossary.md`. Skip (`⏭️`) on `v2.0+` when unchanged.

## Step: `deliverables`
Start Round 1 with **"About this step"** + readable draft briefs in `docs/living/deliverables.md` showing the **5 plain user-facing fields** (`Path & Exact Format`, `Audience & Voice`, `Core Value / Thesis`, separate `Explicitly IN scope` and `Explicitly OUT of scope` lines). Defer `Structure` and heavy non-default checks (such as browser screenshot runners) to architecture/pre-build, and keep `Build References` + `Status` tucked inside a compact AI-maintained folded metadata block at the bottom of `docs/living/deliverables.md`. When `Document language` is Persian, write all keys in Persian (with `(English)` when helpful).

## Step: `specs`
Author or revise focused specs under `docs/living/product/<slug>.md`.
- Start Round 1 with **"About this step" / "درباره این گام"** (what it is, what output it produces, why it helps) followed by a **readable short draft of the actual spec**, disputable assumptions, structured multi-line `⚠️ Concerns` (`Title` / `When it happens` / `Recommendation` / `Risk if kept as-is`, blank line between concerns; only if real risks exist), and open questions.
- Run any `Clear / Partial / Missing` gap check **strictly internally** — never print a coverage-scan table at the top of user-facing analysis files, and use plain status wording (`decided`/`confirmed` and `needs your answer`, never `locked`/`open` or Persian `قفل`/`باز`).
- Ask **1 question per `Q#`** (no numeric cap), materiality-filtered (low-impact defaults → Assumptions), grouped *Core decisions* vs. *Details* when `>6`, each ending in `?` with 1-line **Why it matters**, plus an explicit *"your own option"* on multi-option choices.
- If `02-idea` captured an `architecture-draft.md`, surface *"We already discussed this during `02-idea` — confirm as-is or revise?"* before rewriting.

## Step: `consistency-check` *(optional read-only pre-build pass)*
Before the first build on multi-spec projects, read all `docs/living/` specs read-only to catch: terminology drift, cross-doc contradictions, unquantified adjectives (*"fast"*, *"secure"*, *"intuitive"*), and missing acceptance criteria (checking *spec clarity*, never coding yet). Report concrete findings in plain language before building.

## Step: `build` *(`fresh_session: true`)*
1. Clean-room inputs only (never read closed `docs/versions/` content).
2. Run a 5-point ignore-file check before writing app code: (a) stack-aware `.gitignore` covers build/dependency caches and local DBs, (b) `.dockerignore` excludes `.git`, `.env*`, and `docs/secrets/` when containerized, (c) `.env.example` exists with placeholders only, (d) real `.env*` files are git-ignored, (e) `git check-ignore` passes before first commit.
3. Open/resume an on-disk Build Journal synced to `Active input:` in `docs/living/status.md`.
4. Build cleanly under `deliverables/` (transcribing approved HTML Ground Truth when `design` is active).
5. Run **two context-separated read-only passes** before freezing the Build Journal:
   - **Pass A — Blind Fresh-Eyes Clean-Room Semantic Audit** (*only* deliverable + `deliverables.md` brief).
   - **Pass B — Requirements Convergence Check** (live specs vs. deliverable, ignoring git diffs & `✅` claims; classifies `missing | partial | contradicts | unrequested`; appends `## Convergence Pass N` to the open Build Journal *only* for material gaps; untouched if clean; max 2 auto-passes before escalating).
6. Write build report, freeze journal, clear `Active input: none`, mark `Status: verified` (or `built` if placeholders remain), sync `config.md` + Progress Rail, commit (`Source: assistant`), and hand off.
