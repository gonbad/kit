# Step `03-roadmap`: Plain-Language Roadmap & Environment Check

> **Plain-language goal:** Turn your idea into a clear, right-sized plan of steps — hiding internal Kit jargon unless you ask for it — and check optional online backup and missing tools in one quick step right here.

**This is the only step that scans root `modules/README.md`.**

## Procedure

1. **Read context:** Read `docs/living/sources.md`, `docs/living/profile.md`, `docs/living/config.md`, `docs/living/roadmap.md`, `docs/living/method/conventions.md`, and **`modules/README.md`** (1-line index only; open individual `modules/<id>/MODULE.md` files *only* for capabilities relevant to the user's goal).
2. **Default to Beginner-First Plain Language (zero jargon leakage!):**
   - Assume the user knows **nothing** about Kits, slash commands, internal module names, or technical security until they say they are comfortable in that domain.
   - **Do NOT say** internal words like `module`, `capability ID`, `workflow table`, or `fresh_session` to beginners. Translate choices into everyday questions:
     - *Comfort level per domain:* *"How familiar are you with `<project domain>` and `<software/hosting tools>`? (New to it / Some experience / Comfortable with technical terms)"* — save in `docs/living/config.md` (`Comfort Levels`) so later steps only use technical terms in domains marked comfortable.
     - *Worth-building check:* *"Are you already sure you want to build this, or should we start with one short reality-check step looking at risks and existing alternatives first?"* (maps quietly to `product-discovery` `discover`).
     - *Pace vs. planning depth:* *"Want to get a small working version fast and refine together, or plan screens, data, and details carefully first?"* (maps quietly to `pacing: fast | careful | custom`).
     - *Project shape (never assume one folder!):* If the project has multiple parts (for example a desktop app + central server + web admin panel), ask explicitly whether they belong together or in separate folders — and ask whether **visual screens must be previewed and approved as interactive HTML/CSS/image mockups before any app code is written** (maps quietly to `web-app` + `design`).
     - *Optional capabilities:* Silently map only truly relevant capabilities from `modules/README.md` (e.g., hosting server vs. Kubernetes vs. local-only, GPU notebook, batch worker offloading, multi-layer pipeline, repeatable generator, curated security-skills list). Ask sub-questions **only after** the user confirms wanting that capability!
   - When the user *is* marked experienced in a domain, include a concise folded `> [!note]- Internal details` callout naming the selected modules and step files so they can inspect or customize freely.
3. **Environment, Backup & Tool Check (right here):**
   - Check `docs/living/profile.md` for what is already installed vs. missing for the chosen goal.
   - Ask plain-language yes/no questions **only** for missing items (never nag about things already set up):
     - If remote Git backup is still `unset` (and Git is available): *"Would you like me to save a private backup copy online too, or keep everything only on this computer?"* (Never ask for tokens/passwords in chat or URLs; record `bypassed` if declined so `Kit` never asks again.)
     - List any missing CLI/runtime tools needed by the chosen steps and ask whether to install them now or skip until needed.
4. **Review Round(s) (`docs/versions/vX/vX.0/03-roadmap/`):**
   - Open `<MM>-analysis-roadmap.md` presenting the **plain-language proposed step list** (numbered `04-…`, `05-…`, … with a 1-line outcome for each), `⚠️ Concerns`, Assumptions, strictly **1 question per `Q#`** (no cap, full `?`, 1-line **Why it matters**), optional `## Lesson candidates` (applied immediately to `docs/living/method/conventions.md`).
   - Reconcile inline `COMMENT:` notes cleanly under No-Jumping. Do **not** overwrite user-edited step files on mid-project re-runs without showing the diff first.
5. **Converge & Generate Tailored Steps (`docs/steps/04-<slug>.md`, …):**
   - Write **`docs/living/config.md`** with Comfort Levels, settings (`Pace`, `Remote Git backup`, `Last configured in`), active capabilities/modules (`inactive` preserved on deactivation), **canonical Workflow Table** (`# | Command | Step File | Status | Plain-Language Outcome | Next Action`), and `Approved External Skills` (fail-closed `install_policy: discovery-only` by default).
   - Sync `Remote backup status:` in `docs/living/profile.md`.
   - Generate lean, zero-boilerplate step files on `fast` pace — or thorough step files on `careful` pace — using **valid lowercase ASCII `[a-z0-9-]+` slugs** (transliterate non-Latin titles; reject empty/traversal/symlink names; never silently overwrite existing custom step files). Compute the next step dynamically from `docs/living/config.md` *(optional `fresh_session: true` frontmatter hint only on build steps)*.
   - **Pre-build hygiene defaults automatically wired:** On multi-spec projects, include a brief optional read-only cross-doc consistency check before the first build step; before writing app code, include a 5-line stack-aware `.gitignore`/`.dockerignore`/`.env*` check (and verify `packs/` is git-ignored whenever Kubernetes deployment is selected).
   - Update `docs/living/status.md` (`03-roadmap` → `✅`, `<first-pending>` → `🔵`, `Active step: <first-pending>`, `Current focus: <first-pending>`, Progress Rail derived from `config.md`, `Active input: none`, `Pending review: none`, `Waiting for user: none`, `Next action: /step <first-pending>`), and commit (`Source: assistant`, push if backup enabled).
6. **Hand Off:** Offer the **3-option end-of-step handoff** — **call the active host's native multi-choice picker whenever available** (`ask_question` on Antigravity, `AskUserQuestion` on Claude Code, `request_user_input` on Codex); fall back to plain text *only* if unavailable: (1) read/comment `docs/living/config.md` or any generated step file, (2) move to `<first-pending>` via `ok`/`باشه`/`Tab`/fresh-session `/step <first-pending>`, or (3) do something else — plus Progress Rail and 2-command footer.
