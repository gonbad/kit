# Step `03-roadmap`: Plain-Language Roadmap & Environment Check

> **Plain-language goal:** Turn your idea into a **lean, right-sized plan of steps** (~7–8 total steps by default, expandable if you want deeper standalone docs) — hiding internal jargon unless you ask for it — and check optional online backup and missing tools right here.

**This is the only step that scans root `modules/README.md`.**

## Procedure

1. **Read context:** Read `docs/living/sources.md`, `docs/living/profile.md`, `docs/living/config.md`, `docs/living/roadmap.md`, `docs/living/preferences.md`, and **`modules/README.md`** (1-line index only; open individual `modules/<id>/MODULE.md` files only for capabilities relevant to the user's goal).
2. **Start Lean (~4–5 Extra Steps After `01`–`03`, ~7–8 Total) & Ask Once If More Depth Is Wanted:**
   - Default to a **compact, high-value roadmap** — propose **`~4–5` practical extra steps** (for example: `04-plan-and-architecture`, `05-design-preview` *when visual*, `06-build`, `07-deploy-setup`, `08-deploy` *when hosted* — roughly `7–8` total steps including `01`–`03`).
   - **Explicit depth question:** Ask one crisp question: *"Want to move ahead with this compact plan, or spend more time with separate dedicated steps (for example, standalone UX, data-model, and PRD documents)?"* Only expand into separate spec steps when the user asks for that extra depth.
3. **Default to Beginner-First Plain Language (zero jargon leakage!):**
   - Assume the user knows nothing about internal module names, workflow tables, or technical security until they say they are comfortable in that domain.
   - Ask briefly about:
     - *Comfort level per domain* (save in `docs/living/config.md` under `Comfort Levels`).
     - *Worth-building check:* *"Already sure you want to build this, or start with one short reality-check step looking at risks and existing alternatives?"* (maps quietly to `product-discovery`).
     - *Repeatable task check:* If the user wants a recurring workflow, map quietly to `repeatable-work` (ask first whether they have already completed one run end-to-end!).
     - *Project shape (never assume one folder!):* For multi-part software, ask whether parts belong together or in separate folders — and whether visual screens should be previewed and approved as interactive HTML/CSS mockups before coding (`web-app` + `design`).
     - *Skills:* Offer **pre-reviewed catalog skills directly** (mentioning they require zero re-scanning on this computer after explicit `"yes"` to install); note honestly that only brand-new unlisted packages need a security review first.
     - *Optional capabilities:* Silently map only truly relevant capabilities from `modules/README.md`. Always include ***"Your own option (custom tool, API, or MCP)"*** on every multi-option choice.
   - When marked experienced in a domain, include a concise folded `> [!note]- Internal details` callout naming selected modules and step files.
4. **Environment, Backup & Tool Check:**
   - Check `docs/living/profile.md` for installed vs. missing tools. Ask plain-language yes/no questions **only** for missing items:
     - If `profile.md` shows blocked, `403`, or timed-out access to a needed registry (`pip`/`PyPI`, `npm`, `Docker Hub`, or `GitHub`), silently map **`network-access`** and propose an early step right after `03-roadmap`. If everything is reachable, skip it completely.
     - If remote Git backup is still `unset` (and Git is available): *"Would you like me to save a private backup copy online too (GitHub, self-hosted Git, or your own Git provider), or keep everything only on this computer?"* (Record `bypassed` if declined so `Kit` never asks again.)
     - List only missing CLI/runtime tools needed by chosen steps.
5. **Review Round(s) (`docs/versions/vX/vX.0/03-roadmap/`):**
   - Open `<MM>-analysis-roadmap.md` starting with the 3-line *"About this step"* intro on the first analysis file, then the **lean proposed step list**, multi-line `⚠️ Concerns`, **Assumptions**, strictly **1 question per item** (full `?` + 1-line **Why it matters**), optional `## Lesson candidates` (applied immediately to `docs/living/preferences.md`). Keep the chat reply minimal.
   - Reconcile inline `COMMENT:` notes cleanly under No-Jumping. Do not overwrite user-edited step files on mid-project re-runs without showing the diff first.
6. **Converge & Generate Tailored Steps (`docs/steps/04-<slug>.md`, …):**
   - Write **`docs/living/config.md`** with Comfort Levels, settings (`Pace`, `Remote Git backup`, `Last configured in`), active capabilities/modules, **canonical Workflow Table**, and `Approved External Skills`.
   - Sync `Remote backup status:` in `docs/living/profile.md`.
   - Generate lean or detailed step files using valid lowercase ASCII `[a-z0-9-]+` slugs (reject empty/traversal/symlink names; never silently overwrite custom step files). Include the 3-line *"About this step"* intro requirement on every generated step's first analysis file, plain wording (`decided`/`needs your answer` or `نهایی‌شده`/`منتظر پاسخ شما`), and the 5-line `.gitignore`/`.dockerignore`/`.env*` hygiene check before app code (plus `packs/` check when Kubernetes deployment is active).
   - Update `docs/living/status.md` (`03-roadmap` → `✅`, `<first-pending>` → `🔵`, `Active step: <first-pending>`, `Current focus: <first-pending>`, Progress Rail derived from `config.md`, `Active input: none`, `Pending review: none`, `Waiting for user: none`, `Next action: /step <first-pending>`), and commit (`Source: assistant`, push if backup enabled).
7. **Hand Off (minimal chat reply):** Offer the **3-option end-of-step handoff** (calling the host's native multi-choice picker whenever available: `ask_question`, `AskUserQuestion`, or `request_user_input`): (1) read/comment `docs/living/config.md` or generated step files, (2) move to `<first-pending>` via `ok`/`باشه`/`Tab`/fresh-session `/step <first-pending>`, or (3) do something else — plus Progress Rail and 4-command footer.
