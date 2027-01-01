---
name: step
description: Resume the active or next step, display the plain-language roadmap table, or run a step file from docs/steps/ by number or slug.
---

# /step

Single step dispatcher for `Kit`. Accepts optional arguments:
- `/step` *(no args)* → resumes any active step or open review/Build Journal from `docs/living/status.md`, or runs the next pending step (showing the plain-language roadmap table + Progress Rail if between steps).
- `/step <number>` or `/step <slug>` → runs the matching `docs/steps/<NN>-<slug>.md` file (for example `/step 01`, `/step 01-language`, `/step 03-roadmap`, or `/step 01 en en` with inline arguments).

At session entry, read `CLAUDE.md` (or `AGENTS.md` / `GEMINI.md` — they are byte-identical) if not already loaded in full this turn or after compaction/model switch, `docs/living/preferences.md`, every file listed under its `Always read` section, and any other file in `docs/living/` relevant to the current task. **Never read previous versions' docs in `docs/versions/` unless explicitly asked. Load inactive files outside `docs/` only when executing `docs/steps/03-roadmap.md` or when explicitly referenced as active in `docs/living/config.md`.**

## 1. Fail-Loud Config Check & Drift Detection

1. Inspect `docs/living/config.md` and list filenames inside `docs/steps/`. If `config.md` is malformed or unreadable, report the exact file and error immediately — never silently skip or guess.
2. **Single-order tie-breaker:** `docs/living/config.md`'s Workflow Table is canonical for step order and status. If a step file in `docs/steps/` was manually added, renamed, or deleted compared to the Workflow Table, surface the exact difference plainly and offer to sync `docs/living/config.md` before executing.
3. **Exact mid-step resume:** If `Pending review:` is set in `docs/living/status.md`, read only that open review file and continue reconciliation. If `Active input:` points to an open pre-handoff Build Journal (or an unfilled input file), resume directly from it. When resuming a Minor/Patch `00-input.md` or `NN-issue-*.md` bug report, apply the 4 bug-fix guardrails from `/issue`.

## 2. Select Target Step

4. With **no argument**:
   - If `Lifecycle: fresh` or `Lifecycle: intake`, route to the active starter step (`01-language` or `02-idea`).
   - If a step is marked `🔵` in `config.md`, resume it.
   - Otherwise display the plain-language Workflow Table + Progress Rail and run (or offer) the first remaining `⬜` step.
5. With **`<number>` or `<slug>`**:
   - Match the step row in `docs/living/config.md` or `docs/steps/<NN>-<slug>.md` (case-insensitive prefix or slug match; reject ambiguous matches, `..`, leading `.`, path separators, and symlinks). Pass any trailing tokens as inline arguments (for example `/step 01 en en`).
   - If a step file is malformed or missing, fail loud naming the exact file path.

## 3. Execute Step Cleanly

6. Read **only** the selected `docs/steps/<NN>-<slug>.md` and any active companion guide explicitly named in `docs/living/config.md`.
7. Follow `CLAUDE.md` and `docs/living/preferences.md` strictly:
   - Use saved `Conversation language` from reply #1 and beginner-first plain language unless `docs/living/config.md` marks a domain experienced.
   - Enforce all 3 Safety Floors (secret hygiene, untrusted-input/URL Trust/skill rules — zero local re-scan for pre-reviewed catalog skills — and irreversibility confirmation).
   - Write analysis, drafts, options, questions, and detailed reports inside numbered files in `docs/versions/` (3-line *"About this step"* intro on each step's first analysis file, plain status wording, multi-line `⚠️ Concerns`, 1 question per item with no cap, *"Your own option"* on multi-option choices, `## Lesson candidates` → apply non-conflicting lessons immediately to `docs/living/preferences.md`).
   - For non-trivial builds, keep an on-disk Build Journal synced to `Active input:` in `docs/living/status.md`, and run any optional build verification configured in `docs/living/preferences.md` before freezing the journal and clearing `Active input: none`.
   - Never jump past unresolved inline `COMMENT:` / `نظر:` markers or disputed assumptions.

## 4. Sync Status & Minimal Hand-Off

8. Update the executed step's row in `docs/living/config.md` (`🔵` while in review/progress, `✅` when converged, `⏭️` if skipped) and derive `docs/living/status.md`'s Progress Rail, `Active step:`, `Active input:`, `Pending review:`, `Waiting for user:`, and `Next action:`. Commit (`Source: assistant`, pushing if backup is enabled).
9. Keep the **chat reply minimal (2–5 short lines)** with clickable link(s), 1-line outcome, and exact next action(s):
   - **On `01-language`:** Give **1 direct next action** pointing to `00-idea-input.md` (and `imports/`).
   - **If open questions or pending review remain:** Offer **1 path only** — read `<file>`, answer/comment, save, and reply `done` (`نوشتم`).
   - **If zero open questions remain (`02-idea` onward):** Offer **3 options** using the host's native multi-choice picker when available (`ask_question`, `AskUserQuestion`, or `request_user_input`): (1) read/comment summary or living doc, (2) move to next step (`ok`/`باشه`, `Tab` suggestion, or `/step <next>`), (3) do something else.
   - Display the Progress Rail and 4-command footer (`/in-the-name-of-god` · `/issue` · `/step` · `/new-version`).
