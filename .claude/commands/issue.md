---
name: issue
description: Report a bug or issue in chat; uses the named version folder if provided, otherwise appends a numbered issue doc to the current version.
---

# /issue

Report a bug, defect, or unexpected behavior right inside chat:
- `/issue <description>` → stays in the **current (highest numeric)** version folder and appends the next sequentially numbered issue file (`<NN>-issue-<slug>.md`).
- `/issue <version> <description>` (for example `/issue v1.1.1 <desc>` or `/issue v1.2 <desc>`) → opens/uses that named version folder (flat `docs/versions/vX/vX.Y/` or `docs/versions/vX/vX.Y.Z/`) and saves the issue there.

## Procedure

1. **Load context:** Read `CLAUDE.md` (or `AGENTS.md` / `GEMINI.md` — they are byte-identical) if not already loaded in full this turn or after compaction/model switch, `docs/living/preferences.md`, every file under its `Always read` section, and any task-relevant file in `docs/living/`. Never read previous versions' docs unless explicitly asked.
2. **Choose target version folder (strict rule):**
   - If the user's message names a version (`vX.Y`, `vX.Y.Z`, `X.Y`, or `X.Y.Z`), normalize it to `vX/vX.0/<NN>-issue-<slug>/` (when Major `.0`), or flat `vX/vX.Y/` / `vX/vX.Y.Z/` (when Minor/Patch) under `docs/versions/`, creating the folder if it does not exist, and update `Active phase:` in `docs/living/status.md` if moving to a newer version.
   - If the user did **not** name a version, stay inside the **current (highest)** active version folder and assign the next sequential two-digit prefix (`<NN>-issue-<slug>.md`, lowercase ASCII `[a-z0-9-]+` slug, no overwrite).
3. **Preserve input verbatim & checkpoint (`Source: user`):** Scan for secrets first (redact into `docs/secrets/`), save the report verbatim as the target `<NN>-issue-<slug>.md` (or `00-input.md` when opening a brand-new named version folder), and commit with `Source: user` when Git is available.
4. **Assess & triage read-only (4 Bug-Fix Guardrails):**
   - Inspect the actual affected files read-only and open the next sequential `<MM>-analysis-<slug>.md` containing:
     - **Merit verdict:** `valid` · `likely valid, needs reproduction` · `invalid / not a bug`.
     - **Root-cause class:** Product defect · Project method gap · Kit issue *(write sanitized note to `docs/feedback/YYYY-MM-DD-<slug>.md` if `Kit` issue)*.
     - **Planned fix files** (scope boundary — ask 1 question per item if ambiguous; briefly suggest a newer version only if the scope turns out much larger than the current version, while honoring the user's version rule).
     - Optional `## Lesson candidates` → apply non-conflicting lessons immediately to `docs/living/preferences.md`.
5. **Fix & honest read-only verification (once confirmed or unambiguous):**
   - Track progress in an on-disk Build Journal (`Active input:`) for non-trivial fixes and stay strictly inside planned files; if the root-cause hypothesis breaks mid-fix, **stop editing**, record under **Deviations from Assessment**, and re-triage.
   - Run read-only verification (never sneak unlogged edits into verification) and report an honest verdict (**`verified` · `partial` · `failed`**) listing every `not-run` check plainly — never mark a fix `verified` unless the original reported symptom was actually exercised.
   - Update `docs/living/status.md`, freeze the journal (`Active input: none`), commit (`Source: assistant`, push if backup enabled), and send a **minimal chat reply** (2–5 short lines: link, 1-line verdict/outcome, next action or choices).
