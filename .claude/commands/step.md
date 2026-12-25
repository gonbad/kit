---
name: step
description: Resume the active or next step, display the plain-language roadmap table, or run a step file from docs/steps/ by number or slug.
---

# /step

Single step dispatcher for `Kit`. Accepts optional arguments:
- `/step` *(no args)* → resumes any active step or open review/Build Journal from `docs/living/status.md`, or runs the next pending step (showing the plain-language roadmap table + Progress Rail if between steps).
- `/step <number>` or `/step <slug>` → runs the matching `docs/steps/<NN>-<slug>.md` file (for example `/step 01`, `/step 01-language`, `/step 03-roadmap`, or `/step 01 en en` with inline arguments).

From the Project root read `docs/constitution/` (`protocol.md`, `workspace.md`, `examples.md`), `docs/living/profile.md`, `docs/living/status.md`, `docs/living/config.md`, `docs/living/sources.md`, `docs/living/glossary.md`, `docs/living/deliverables.md`, `docs/living/roadmap.md`, `docs/living/method/conventions.md`, and `docs/living/method/references.md`. **Load inactive files outside `docs/` only when executing `docs/steps/03-roadmap.md` or when explicitly referenced as active in `docs/living/config.md`.**

## 1. Fail-Loud Config Check & Drift Detection

1. Inspect `docs/living/config.md` and list filenames inside `docs/steps/`. If `config.md` is malformed or unreadable, report the exact file and error immediately — never silently skip or guess.
2. **Single-order tie-breaker:** `docs/living/config.md`'s Workflow Table is canonical for step order and status. If a step file in `docs/steps/` was manually added, renamed, or deleted compared to the Workflow Table, surface the exact difference plainly and offer to sync `docs/living/config.md` before executing.
3. **Exact mid-step resume:** If `Pending review:` is set in `docs/living/status.md`, read only that open review file and continue reconciliation. If `Active input:` points to an open pre-handoff Build Journal (or an unfilled input file), resume directly from it — no special user explanation required. When resuming a Minor `docs/versions/vX/vX.Y/00-input.md` bug report, apply the 4 bug-fix guardrails from `/new-version` (merit verdict, root-cause class, scope-bounded fix with `Deviations from Assessment`, and read-only honest verification verdict).

## 2. Select Target Step

4. With **no argument**:
   - If `Lifecycle: fresh` or `Lifecycle: intake`, route to the active starter step (`01-language` or `02-idea`).
   - If a step is marked `🔵` in `config.md`, resume it.
   - Otherwise display the plain-language Workflow Table + Progress Rail and run (or offer) the first remaining `⬜` step.
5. With **`<number>` or `<slug>`**:
   - Match the step row in `docs/living/config.md` or `docs/steps/<NN>-<slug>.md` (case-insensitive prefix or slug match; reject ambiguous matches clearly, and reject `..`, leading `.`, path separators `/` or `\`, and symlinks). Pass any trailing tokens as inline arguments to that step (for example `/step 01 en en`).
   - If a step file is malformed or missing, fail loud naming the exact file path.

## 3. Execute Step Cleanly

6. Read **only** the selected `docs/steps/<NN>-<slug>.md` and any active module companion guide explicitly named in `docs/living/config.md`.
7. Follow `docs/constitution/protocol.md` strictly:
   - Use saved `Conversation language` from reply #1 and beginner-first plain language unless `docs/living/config.md` marks a domain experienced.
   - Enforce all **3 Safety Guardrails** (secret redaction, Untrusted-Input & URL Trust Policy, irreversibility confirmation).
   - Enforce **plain-language orientation & readable drafts:** On every step's first analysis file (e.g., `01-analysis-*.md`, or whichever `NN-analysis-*.md` opens the step), include a 3-line **About this step** (`درباره این گام`) intro explaining what the step is, what output it produces, and why it helps. On spec steps, present a short readable spec draft + disputable assumptions + questions (keeping any `Clear / Partial / Missing` gap check strictly internal — never print a coverage-scan table at the top of user-facing docs!). Use plain status words (`decided`/`confirmed` and `needs your answer`, or Persian `نهایی‌شده`/`تأییدشده` and `منتظر پاسخ شما` — never `قفل`/`باز`).
   - Enforce **multi-line structured `⚠️ Concerns`** (`Title`, `When it happens`, `Recommendation`, `Risk if kept as-is` / Persian `عنوان نگرانی`, `شرح (چه زمانی رخ می‌دهد)`, `پیشنهاد`, `ریسک`; blank line between separate concerns — never one wall-of-text line).
   - Enforce **one question per question item & open choices** (no numeric cap, materiality filter, full `?`/`؟`, 1-line **Why it matters:** / **چرا مهم است:**, one option per line with pros/cons when meaningful, explicitly offering ***"Your own option (custom tool, API, or MCP)"*** on multi-option choices, one blank `**Answer:**` — in Persian docs use **`سؤال ۱.`** / `۱.`, **`الف`، `ب`، `ج`...**, **`**پاسخ شما:**`**, Persian field keys with `(English)` when helpful, acronym exception, `به واقع` only when a mixed line genuinely starts with a Latin token or acronym, and mid-line keep coherent single Latin phrases intact while separating two distinct adjacent non-Persian phrases/tokens/numbers with a short Persian connector or `به واقع`).
   - Append 2–4 line `## Lesson candidates` on corrections/preferences/defects and apply non-conflicting project lessons immediately to always-read `docs/living/method/conventions.md` (emitting 1 handoff line only if a step file also changed; never editing `docs/constitution/` or `docs/commands/`).
   - For non-trivial builds, obey Clean-Room isolation, keep an on-disk Build Journal synced to `Active input:` in `docs/living/status.md`, and run both context-separated read-only passes (**Blind Fresh-Eyes Clean-Room Semantic Audit** + separate **Requirements Convergence Check**, max 2 auto-passes; optional on fast prototypes) before freezing the journal and clearing `Active input: none`.
   - Never jump past unresolved inline `COMMENT:` / `نظر:` markers or disputed assumptions.

## 4. Sync Status & Hand Off (1-or-3-Option Rule)

8. Update the executed step's row in `docs/living/config.md` (`🔵` while in review/progress, `✅` when converged, `⏭️` if skipped) and derive `docs/living/status.md`'s Progress Rail, `Active step:`, `Active input:`, `Pending review:`, `Waiting for user:`, and `Next action:`. Commit (`Source: assistant`, pushing if backup is enabled).
9. **End-of-turn branching:**
   - **On `01-language`:** Give **1 direct next action** pointing to `00-idea-input.md` (and `existing/`), mentioning passively that languages can be changed anytime via `/step 01-language`.
   - **If open questions or pending review remain:** Offer **1 path only** — *"Read `<file>`, answer or add inline `COMMENT:` notes, save, and reply **`done`** (`نوشتم`)."*
   - **If zero open questions remain (from `02-idea` onward):** Offer **3 options** — **call the active host's native multi-choice picker whenever available** (`ask_question` on Antigravity, `AskUserQuestion` on Claude Code, `request_user_input` on Codex); fall back to plain text *only* when the host lacks a native picker:
     1. Read the summary or living document and add inline `COMMENT:` notes.
     2. Move to the next remaining step from `docs/living/config.md` (accepting `ok` / `باشه` or the host's `Tab` prompt suggestion when available, and naming the exact `/step <next>` command for continuing in a fresh session).
     3. Do something else (captured verbatim).
   - Display the Progress Rail and 2-command footer (`/step` · `/new-version`).
