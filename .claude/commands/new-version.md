---
name: new-version
description: Close the active version cleanly and open a Minor fix/iteration or Major release (supports major, minor, or description arguments).
---

# /new-version

Close out the active version (`vX.Y`) cleanly and open the next **Minor (`vX.(Y+1)`)** or **Major (`v(X+1).0`)** version.

Accepts optional arguments:
- `/new-version` *(no args)* → asks one crisp question before branch rollover (`Minor` vs. `Major`).
- `/new-version minor` or `/new-version <bug or change description>` → opens **Minor `vX.(Y+1)`** directly (flat folder `docs/versions/vX/vX.(Y+1)/`).
- `/new-version major` or `/new-version v(X+1).0 [goal]` → opens **Major `v(X+1).0`** (staged delta folder `docs/versions/v(X+1)/v(X+1).0/`).

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`, `examples.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/config.md`, `docs/living/sources.md`, `docs/living/glossary.md`, `docs/living/deliverables.md`, `docs/living/roadmap.md`, `docs/living/method/conventions.md`, and `docs/living/method/references.md`.

## 1. Preflight Check

1. Confirm active version (`vX.Y`), active branch (`vX.Y`, or `none` when Git is unavailable), and default branch (`main`/`master`, or `none` when Git is unavailable).
2. If arguments were supplied AND Section 1 or Section 2 pauses for review, save the request verbatim (secret-redacted) as the next `<MM>-pending-next-version.md` inside `docs/versions/vX/vX.0/<NN>-closeout/` (where `<NN>` is the next sequential step folder number for Major) or `docs/versions/vX/vX.Y/` (Minor) with `Source: user`.
3. Check for open `Pending review:`, open Build Journal in `Active input:`, unresolved `COMMENT:` / `نظر:` markers across the active version folder, `docs/living/`, `docs/steps/`, or `deliverables/`, and uncommitted user edits. Resolve them before closing.
4. Check `git status` and `git check-ignore` so zero secrets, `.env*`, or personal books are staged or exposed.

## 2. Lessons Curation & Cross-Step Consistency Check

5. Gather any uncurated **Lesson candidates** from the active version folder (most non-conflicting project lessons are already in `docs/living/method/conventions.md` from the every-round rule). Run a brief **cross-step consistency check** across `docs/living/method/conventions.md`, `docs/living/config.md`, and `docs/steps/*.md` (never editing immutable `docs/constitution/` or `docs/commands/`).
6. If any uncurated lesson or cross-step conflict needs a decision, open `<MM>-analysis-lessons.md` inside `docs/versions/vX/vX.0/<NN>-closeout/` (Major) or `docs/versions/vX/vX.Y/` (Minor), update `docs/living/status.md` (`Pending review:`), commit (`Source: assistant`), and converge before clearing `Pending review: none` and continuing into Sections 3–5.

## 3. Sanitized Kit Feedback Check

7. If the closing version exposed friction inside `Kit` itself (not your product), write a unique sanitized note in `docs/feedback/YYYY-MM-DD-<slug>.md` (lower-ASCII kebab-case, no overwrite, zero secrets/personal paths/private project data) recording `Kit version:` from `docs/constitution/workspace.md`, affected rule/command/step, expected vs. observed behavior, impact, and a sanitized example.

## 4. Final Verification & Branch Rollover

8. Run agreed verification checks from `docs/living/deliverables.md` and `docs/living/config.md` honestly (mark un-run checks `not-run`). Commit converged closeout changes on `vX.Y` with `Source: assistant`.
9. Determine `vNEXT` (`Minor` vs. `Major`) from supplied arguments or saved `*-pending-next-version.md` (asking once if omitted or if a description clearly adds a brand-new external deliverable). Confirm explicitly once if merging/pushing the default branch triggers live deployment or public publication (unless pre-authorized in `docs/living/method/conventions.md`).
10. When Git is available: switch to default branch, merge `vX.Y`, push when backup is enabled (verifying remote ref), delete merged `vX.Y` locally (and remotely if pushed), and create and switch to `vNEXT`. Regardless of Git availability, create the next version folder: `docs/versions/vX/vX.(Y+1)/` (Minor) or `docs/versions/v(X+1)/v(X+1).0/02-idea/` (Major; `01-language` is skipped `⏭️`).

## 5. Open Next Version

### A. Minor Version (`vX.(Y+1)` — Flat Folder + 4 Bug-Fix Guardrails)

11. **If a description/bug argument was supplied:** save it verbatim (secret-redacted) as `docs/versions/vX/vX.(Y+1)/00-input.md` (`Source: user` when Git is available), inspect affected files read-only, and open `01-analysis-<slug>.md` including:
    - **Merit verdict:** `valid` · `likely valid, needs reproduction` · `invalid / not a bug`.
    - **Root-cause class:** Product defect · Project method gap · Kit issue.
    - **Planned fix files** (scope boundary — ask one question per `Q#` if ambiguous).
    - Update `docs/living/status.md` (`Active phase: vX.(Y+1)`, `Active branch: vX.(Y+1)` or `none`, `Active step: none`, `Current focus: vX.(Y+1) analysis`, `Active input: none`, `Pending review: docs/versions/vX/vX.(Y+1)/01-analysis-<slug>.md`, `Waiting for user: none`, `Next action: review 01-analysis-<slug>.md and reply done`, Minor Progress line), commit (`Source: assistant`, push if backup enabled), and offer the 1-path handoff + 2-command footer.
    - **During the subsequent fix (`02-build-journal-<slug>.md`):** point `Active input:` to the open journal while fixing and stay inside planned files; if the root-cause hypothesis breaks mid-fix, **stop editing**, record under **Deviations from Assessment**, and re-triage.
    - **Read-only verification pass:** never sneak unlogged edits into verification; report an honest verdict (**`verified` · `partial` · `failed`**) listing any `not-run` check plainly — never mark a fix `verified` unless the original reported symptom was actually exercised — then freeze the journal and clear `Active input: none` and `Pending review: none`.
12. **If opened with NO description:** write a short deletable `docs/versions/vX/vX.(Y+1)/00-input.md` in `Document language`, update `docs/living/status.md` (`Active phase: vX.(Y+1)`, `Active branch: vX.(Y+1)` or `none`, `Active step: none`, `Current focus: vX.(Y+1) input`, `Active input: docs/versions/vX/vX.(Y+1)/00-input.md`, `Pending review: none`, `Waiting for user: none`, `Next action: describe changes in 00-input.md and reply done`, Minor Progress line), commit (`Source: assistant`, push if backup enabled), and hand off. When the user later fills `00-input.md` with a bug report and replies `done`, apply the same 4 bug-fix guardrails from step 11.

### B. Major Version (`v(X+1).0` — Staged Delta Mode)

13. Reuse existing `profile.md`, languages, Git backup, Comfort Levels, active capabilities, and `Approved External Skills` in `docs/living/config.md`. Update `docs/living/config.md`'s Workflow Table for `v(X+1).0` delta mode: set `01-language` → `⏭️`, `02-idea` → `🔵`, `03-roadmap` → `⬜`, and reset existing `04+` rows to `⬜` (preserved for delta skip review in `03-roadmap` without deleting prior step files). If a goal was supplied, save it verbatim in `docs/versions/v(X+1)/v(X+1).0/02-idea/00-input.md` (`Source: user` when Git is available); otherwise create a deletable `00-input.md` in `Document language`. Update `docs/living/status.md` (`Lifecycle: intake`, `Active phase: v(X+1).0`, `Active branch: v(X+1).0` or `none`, `Active step: 02-idea`, `Current focus: 02-idea`, `Active input: docs/versions/v(X+1)/v(X+1).0/02-idea/00-input.md`, `Pending review: none`, `Waiting for user: none`, `Next action: /step 02-idea`, `Progress (v(X+1).0 ...): ⏭️ 01-language · 🔵 02-idea · ⬜ 03-roadmap · ⬜ …`), commit (`Source: assistant`, push if backup enabled), and show the 2-command footer (`/step` · `/new-version`).
