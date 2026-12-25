# Multi-Component App & Web Pipeline Guide

Adapt depth freely to `Pace` (`fast` may combine `web-prd`..`web-arch` into one compact brief; `careful` keeps each focused spec separate). Apply every step to **all confirmed components** (e.g., Desktop, API Gateway, Web Admin).

## 1. `web-prd` (`docs/living/product/prd.md`)
- Start Round 1 with a short **"About this step" / "درباره این گام"** intro (what this step is, what output it produces, why it helps).
- Present a **readable draft** of the problem, target users, **per-surface** audience environment (OS/devices/browsers/literacy — distinct from operator `profile.md`), core journeys, separate `Explicitly IN scope` and `Explicitly OUT of scope` lists, and non-goals → `docs/living/roadmap.md`, followed by disputable assumptions and open questions (no printed coverage table; use plain wording `decided`/`needs your answer` or `نهایی‌شده`/`منتظر پاسخ شما`).

## 2. `web-data` (`docs/living/product/data-model.md`)
- Start Round 1 with **"About this step"** + readable plain-noun draft of business entities, ownership, relationships, lifecycle states, and concurrency invariants before committing to schemas, plus per-role permissions, retention, and backup expectations.

## 3. `web-ux` (`docs/living/product/ux.md`)
- Start Round 1 with **"About this step"** + readable screen/route inventory draft **per surface**, navigation, forms/validation, empty/loading/error states, accessibility (keyboard, focus, contrast).
- **When any surface is RTL (e.g., Persian):** logical CSS properties (`start`/`end`), numeral policy, bidi isolation for emails/URLs/IDs, directional icons (forward points left, closed carets point left, expanded carets point down).

## 4. `web-arch` (`docs/living/product/architecture.md`)
- Start Round 1 with **"About this step"**. If `02-idea` left an `architecture-draft.md`, surface *"We already discussed this during `02-idea` — confirm as-is or revise?"* first.
- Include deliverable **structure / key components** and any non-default verification checks deferred from `deliverables.md`, stack tailored to `docs/living/profile.md` (citing real RAM/CPU/disk facts — e.g., Rust/Tauri cache vs. Electron disk footprint on tight disks), exact folder layout for every component, auth/session & security boundaries (parameterized SQL, output encoding/XSS defense, CSRF, rate limits), API contract, error handling, and deployment target (VPS, Kubernetes, or your own platform/API/MCP).

## 5. `build` *(`fresh_session: true`)*
- **Mandatory 5-line pre-build ignore hygiene check:** Verify stack-aware `.gitignore`, `.dockerignore` (if containerized), and `.env.example` exist before writing app code — ensure `.env*`, build caches (`node_modules/`, `target/`, `dist/`), and local DBs are never committed.
- Open/resume Build Journal synced to `Active input:` in `docs/living/status.md`.
- Keep zero upstream secrets/API keys inside client-side bundles (desktop/browser).
- When `design` is active, **do not write UI code until approved interactive HTML/CSS/SVG/image previews exist for that surface**, then transcribe them as ground truth.

## 6. `web-verify`
- **Pass A — Blind Fresh-Eyes Clean-Room Semantic Audit** (*only* deliverable + `deliverables.md` brief).
- **Pass B — Separate Requirements Convergence Check** (full live specs vs. built deliverables, ignoring git diffs/`✅` claims; optional on `fast` pace).
- **Pass C (agreed checks only):** Unit/integration/e2e tests, lint/typecheck/build, and agreed visual/RTL checks (never run unrequested heavy rendering suites). Separate technical verification from human acceptance and live deployment.
