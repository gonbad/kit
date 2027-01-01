---
name: new-version
description: Close the active version cleanly and open a Minor fix/iteration or Major release folder (supports major, minor, or description arguments).
---

# /new-version

Close out the active version (`vX.Y` or `vX.Y.Z`) cleanly and open the next **Minor (`vX.(Y+1)`)**, **Patch (`vX.Y.Z`)**, or **Major (`v(X+1).0`)** version folder.

Accepts optional arguments:
- `/new-version` *(no args)* → asks one crisp question (`Minor` vs. `Major`).
- `/new-version minor` or `/new-version <bug or change description>` → opens **Minor `vX.(Y+1)`** directly (flat folder `docs/versions/vX/vX.(Y+1)/`).
- `/new-version vX.Y.Z [description]` → opens **Patch `vX.Y.Z`** (flat folder `docs/versions/vX/vX.Y.Z/`).
- `/new-version major` or `/new-version v(X+1).0 [goal]` → opens **Major `v(X+1).0`** (staged delta folder `docs/versions/v(X+1)/v(X+1).0/`).

At session entry, read `CLAUDE.md` (or `AGENTS.md` / `GEMINI.md` — they are byte-identical) if not already loaded in full this turn or after compaction/model switch, `docs/living/preferences.md`, every file under its `Always read` section, and any task-relevant file in `docs/living/`. **Never read previous versions' docs unless explicitly asked.**

## 1. Preflight Check

1. Confirm active version (`vX.Y` or `vX.Y.Z`).
2. If arguments were supplied AND Section 1 or Section 2 pauses for review, save the request verbatim (secret-redacted) as the next `<MM>-pending-next-version.md` inside `docs/versions/vX/vX.0/<NN>-closeout/` (creating it if it does not exist yet; Major) or the active flat Minor/Patch folder with `Source: user`.
3. Check for open `Pending review:`, open Build Journal in `Active input:`, unresolved `COMMENT:` / `نظر:` markers across the active version folder, `docs/living/`, `docs/steps/`, or `deliverables/`, and uncommitted user edits. Resolve them before closing.
4. Check `git status` and `git check-ignore` so zero secrets, `.env*`, `/imports/*`, `packs/`, or personal books are staged or exposed.

## 2. Lessons Curation & Cross-Step Consistency Check

5. Gather any uncurated **Lesson candidates** from the active version folder (most non-conflicting lessons are already in `docs/living/preferences.md` from the every-round rule). Run a brief cross-step consistency check across `docs/living/preferences.md`, `docs/living/config.md`, and `docs/steps/*.md` (leaving `CLAUDE.md`/`AGENTS.md`/`GEMINI.md` and `docs/commands/` untouched unless explicitly requested).
6. If any uncurated lesson or cross-step conflict needs a decision, open `<MM>-analysis-lessons.md` inside the closeout/active folder, update `Pending review:` in `docs/living/status.md`, commit (`Source: assistant`), and converge before continuing.

## 3. Sanitized Kit Feedback Check

7. If the closing version exposed friction inside `Kit` itself (not your product), write a unique sanitized note in `docs/feedback/YYYY-MM-DD-<slug>.md` (lowercase ASCII kebab-case, no overwrite, zero secrets/personal paths/private project data) recording `Kit version:` from `CLAUDE.md`, affected rule/command/step, expected vs. observed behavior, impact, and a sanitized example.

## 4. Final Verification & Next Version Folder

8. Run agreed verification checks from `docs/living/deliverables.md`, `docs/living/config.md`, and `docs/living/preferences.md` honestly (mark un-run checks `not-run`). Commit converged closeout changes with `Source: assistant` (push if backup is enabled).
9. Determine `vNEXT` (`Minor`, `Patch`, or `Major`) from supplied arguments or saved `*-pending-next-version.md` (asking once if omitted or if a description clearly adds a brand-new external deliverable). Create the next version folder: `docs/versions/vX/vX.(Y+1)/` (Minor), `docs/versions/vX/vX.Y.Z/` (Patch), or `docs/versions/v(X+1)/v(X+1).0/02-idea/` (Major; `01-language` is skipped `⏭️`).

## 5. Open Next Version

### A. Minor (`vX.(Y+1)`) or Patch (`vX.Y.Z`) — Flat Folder

10. **If a description/bug argument was supplied:** save it verbatim (secret-redacted) as `00-input.md` (`Source: user`), run the 4 bug-fix guardrails from `/issue` (merit verdict, root-cause class, planned fix files, scope-bounded fix + `Deviations from Assessment`, read-only honest verification verdict), update `docs/living/status.md`, commit (`Source: assistant`), and send a minimal chat reply.
11. **If opened with NO description:** write a short deletable `00-input.md` in `Document language`, update `docs/living/status.md` (`Active phase: vNEXT`, `Active step: none`, `Current focus: vNEXT input`, `Active input: <path>/00-input.md`, `Pending review: none`, `Waiting for user: none`, `Next action: describe changes in 00-input.md and reply done`), commit (`Source: assistant`, push if backup enabled), and send a minimal chat reply.

### B. Major (`v(X+1).0`) — Staged Delta Mode

12. Reuse existing `preferences.md`, `profile.md`, languages, Git backup, Comfort Levels, active capabilities, and `Approved External Skills` in `docs/living/config.md`. Update `config.md`'s Workflow Table: set `01-language` → `⏭️`, `02-idea` → `🔵`, `03-roadmap` → `⬜`, and reset existing `04+` rows to `⬜`. Save any supplied goal verbatim in `docs/versions/v(X+1)/v(X+1).0/02-idea/00-input.md` (`Source: user`), or create a deletable `00-input.md` in `Document language`. Update `docs/living/status.md` (`Lifecycle: intake`, `Active phase: v(X+1).0`, `Active step: 02-idea`, `Current focus: 02-idea`, `Active input: ...`, `Pending review: none`, `Waiting for user: none`, `Next action: /step 02-idea`, `Progress (v(X+1).0): ⏭️ 01-language · 🔵 02-idea · ⬜ 03-roadmap · ⬜ …`), commit (`Source: assistant`, push if backup enabled), and send a minimal chat reply with the 4-command footer.
