# Workspace Constitution (`Kit`)

Kit version: 1.2.0

## 1. Unified Kit Identity

This **Project (`پروژه`)** uses **`Kit` (`کیت`)** — a single, zero-install, pure-Markdown workspace template supporting fast prototypes, careful spec-driven products, multi-component software apps, visual design previews, repeatable multi-instance workflows, bulk offloading, layered pipelines, Colab GPU work, restricted-network access (when needed), VPS/Kubernetes/custom-platform (API/MCP) deployment, and product discovery through **2 fixed core commands** (`/step` and `/new-version`).

Every Project is one repository, one Obsidian vault (`docs/`), and one unified version history (`docs/versions/v1/`, `docs/versions/v2/`, …).

## 2. Three-Zone Workspace Layout & Reading Discipline

- `docs/constitution/` — Immutable core rules (`protocol.md`, `workspace.md`, `examples.md`). Never hand-edit for project-specific lessons (write those to `docs/living/method/conventions.md`).
- `docs/commands/` — Canonical bodies of the 2 core commands (`/step`, `/new-version`), mirrored byte-identically in `.claude/commands/`, `.opencode/commands/`, and `.agents/skills/*/SKILL.md`.
- `docs/steps/` — Ordered Markdown step files executed by `/step`:
  - **3 starter steps (always present):** `01-language.md`, `02-idea.md`, `03-roadmap.md`.
  - **Dynamic tailored steps (`04-<slug>.md`, `05-<slug>.md`, …):** Written by `03-roadmap` based on your goal, pace, and project shape.
  - **Canonical tie-breaker:** `docs/living/config.md` is canonical for step order and completion status. If you manually add, rename, or remove a file in `docs/steps/`, `/step` detects the drift and offers to sync `config.md` cleanly.
- `docs/living/` — Editable converged truth (always read at session entry):
  - `status.md` — Active version, branch, active step, live `Active input:` (open Build Journal or input file), `Pending review:`, Progress Rail, next action, and dated history.
  - `profile.md` — Saved languages, auto-detected operator capabilities, Git/remote status.
  - `config.md` — Comfort levels per domain, active settings, active capabilities, **canonical Workflow Table**, and audited external skills (`install_policy`, pinned 40-char `commit_sha`, `audited_date`, `scanners_passed`).
  - `sources.md` — Distilled goal and per-step reuse rules for `existing/` and external paths (zero blind copying).
  - `glossary.md` — Shared domain vocabulary (EN/FA or audience terms).
  - `deliverables.md` — Contract registry for every external deliverable under `deliverables/` (5 plain user-facing brief fields — including separate `Explicitly IN scope` and `Explicitly OUT of scope` lines — plus a folded AI-maintained internal metadata block for `Build References` and `Status`).
  - `roadmap.md` — Deferred ideas and future versions.
  - `method/conventions.md` — Always-read standing preferences, Informed Overrides, anti-patterns, pre-authorizations, and **immediately applied non-conflicting per-round lessons**.
  - `method/references.md` — `gold` / `avoid` exemplars.
  - `product/` *(created on demand)* — Variable product specs (`prd.md`, `data-model.md`, `ux.md`, `architecture.md`, etc.).
- `docs/versions/` — Append-only history grouped by Major line (`v1/v1.0/<NN>-<slug>/` staged; `v1/v1.Y/` flat).
- `docs/feedback/` — Sanitized `Kit` friction notes (zero secrets or private project data).
- `docs/secrets/` — Git-ignored credentials with owner-only permissions.
- `existing/` — Git-ignored drop folder for prior projects and reference samples (`existing/README.md` stays tracked).
- `deliverables/` — Tracked root directory for all audience-facing outputs (software apps keep their own docs inside `deliverables/<app>/docs/`).

**Clean-room `/step` & token discipline:**
- At session entry, read `docs/living/` (never inactive files outside `docs/`). Closed records in `docs/versions/` stay unread unless needed as concrete evidence or explicitly requested.
- During build steps, follow `protocol.md` Invariant 10 strictly: read only `docs/constitution/`, `docs/living/`, mapped clean Build references, active module guides listed in `docs/living/config.md`, and the target deliverable itself (listing filenames inside the active version folder only to assign sequential numbers, and resuming only the open Build Journal named in `Active input:`).

## 3. Languages & RTL Direction

Manage 4 language roles independently — never let input language or pasted transcripts override saved settings:
1. **Conversation language** (`profile.md`): Used from reply #1 for all chat replies, explanations, and handoffs.
2. **Document language** (`profile.md`): Used for ordinary notes, living documents, and analysis rounds.
3. **Product audience language**: Used for all end-user copy, UI strings, and audience examples.
4. **Technical English**: API/CLI procedures, identifiers, commands, paths, and verbatim quotes stay in English.

For Persian (RTL) Markdown documents (and RTL UIs):
- **Every mixed Persian–English line starts with a Persian word:** prose lines, bullets, headings, and table-label cells must begin with a Persian word (excluding pure-English fenced code blocks, standalone pure-English commands/paths, and YAML frontmatter). Prefer a natural Persian opener first; prepend **`به واقع`** *only* when a mixed line genuinely begins with a Latin token, identifier, or acronym and has no natural Persian opening word.
- **Mid-line adjacent non-Persian tokens rule:** Inside a Persian sentence, keep a **single coherent multi-word Latin phrase, title, or backticked command** intact (zero Persian connectors inserted inside it — e.g., `harry potter and the goblet of fire` or `` `docker compose up` ``). However, whenever **two distinct non-Persian phrases, identifiers, acronyms, or numbers** sit next to each other separated only by spaces or punctuation, insert a short natural Persian connector (`و`، `یا`، `با`، `در`، `از`، `نسخه`، `برای`) — or **`به واقع`** when no smoother word fits — so RTL ordering stays unambiguous.
- **Plain status wording (zero confusing jargon):** In Persian user-facing docs, write **`نهایی‌شده` / `تأییدشده`** (never `قفل`) and **`منتظر پاسخ شما` / `هنوز تصمیم‌گیری نشده`** (never `باز`). In English, write **`decided` / `confirmed`** (never `locked`) and **`needs your answer`** where `open` is ambiguous.
- **Universal Persian labels & keys:** When `Document language` is Persian, write **all** headings, section titles, field keys (including `deliverables.md`), table column headers, status tags, and option labels in Persian — never standalone English keys like `Q1`, `Answer:`, `Why it matters:`, `Explicitly IN scope:`, or `Explicitly OUT of scope:`. Use **`سؤال ۱.`** (or `۱.`), **`چرا مهم است:`**, **`**پاسخ شما:**`**, and separate **`آنچه صراحتاً باید باشد (در محدوده پروژه):`** / **`آنچه صراحتاً نباید باشد (خارج از محدوده):`** lines. When pure Persian would lose precision or lacks a standard equivalent, write **`اصطلاح فارسی (English equivalent)`**.
- **Acronym exception:** Well-known technical acronyms (`MCP`, `API`, `URL`, `CLI`, `RTL`, `LTR`, `HTML`, `CSS`, `SVG`, `SQL`, `JWT`, `TLS`, `RBAC`, `JSON`, `YAML`, `SSH`, `GPU`, `OTP`, `ACP`, `UI`, `UX`) do not need forced Persian translations — still prepend **`به واقع`** if a mixed line begins with one.
- **One option per line + Persian letters:** List every choice on its own line labeled **`الف`، `ب`، `ج`، `د`...** (never `A`/`B`/`C`), noting clear strengths/weaknesses (`مزیت` / `محدودیت`) when meaningful.
- **UI RTL checks:** Isolate Latin commands/paths and verify rendered RTL alignment when visual checks are agreed (forward points left, closed disclosure carets point left, expanded carets point down).

## 4. Two-Layer Capability Personalization & Adaptive Expertise

- **Operator capabilities** (`profile.md`): Auto-detect OS, shell, CPU, RAM, virtualization, installed tools, disk space, network reachability/mirrors, and AI host tools (web search, image generation, subagents, native multi-choice picker such as `ask_question`, `AskUserQuestion`, or `request_user_input`, next-step `Tab` suggestions). Cite real facts when recommending stacks (e.g., *"keep Docker images minimal: 16 GB free disk"*).
- **Audience environment** (`deliverables.md` and product specs): Keep end-user OS, devices, and literacy separate from operator capabilities.
- **Beginner-first adaptive tone (`config.md`):** Assume zero familiarity with Kits, slash commands, security jargon, or the domain stack until the user marks comfort in that domain. Switch to technical terminology *only* in domains marked experienced.

## 5. Git, Branches, Backup, Submodules & Secrets

- **1-to-1 working branches:** `v1.0`, `v1.1`, `v2.0`, … branched from `main`/`master`.
- **Silent local Git first:** `01-language` sets up local Git (attempting install if missing; falling back honestly only if install fails or is declined) with zero remote prompt. `03-roadmap` checks optional remote backup once and records either the verified user-owned remote or `bypassed`.
- **Milestone backup:** When a verified user-owned remote exists and backup is enabled, push reviewed checkpoints on the active working branch automatically and report offline/pending backups honestly.
- **Separate Git repos for deliverables:** Use explicit Git submodules (`.gitmodules`) or `.gitignore` — never commit an unregistered nested `.git`.
- **Secrets:** Store exclusively in git-ignored `docs/secrets/` (owner-only permissions; runtime `.env` files stay git-ignored too). Check `git check-ignore` and staged files before every commit/push.

## 6. Verification, Progress Rail & Standard Footer

- **Verification ≠ acceptance:** Separate (1) blind Fresh-Eyes Audience Audit, (2) Requirements Convergence Check, (3) agreed automated/build/visual checks, (4) human acceptance, and (5) live deployment. Never claim checks that did not run; never mark a bug fix `verified` unless the original symptom was actually exercised.
- **Progress Rail (displayed at every handoff, derived directly from `docs/living/config.md`):**
  - Icons: `✅` done · `🔵` active · `⬜` remaining · `⏭️` skipped.
  - Starter/Major format: `Progress (v1.0 on branch v1.0): ✅ 01-language · ✅ 02-idea · 🔵 03-roadmap · ⬜ …`
  - Minor format: `Version v1.1 on branch v1.1 · Focus: <summary> · Pending review: <path or none> · Next: <action>`
- **Footer:** End every handoff with the exact next action (noting when a fresh session is recommended, e.g., before builds) and the 2 commands:
  `/step` (continue active/next step or jump to `<number | slug>`) · `/new-version` (close version & open Minor fix or Major release).
