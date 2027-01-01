---
id: bulk-free-ai
name: "Bulk Free-AI Offloading (کار حجیم با هوش مصنوعی رایگان)"
category: execution
default: false
summary: "Two-layer free/low-cost CLI bulk-offloading worker, optional Layer-2 supervisor, and 3-layer JSON triage + coverage checks."
requires: []
conflicts: []
steps: ["bulk-plan", "bulk-run", "bulk-triage"]
---

# Bulk Free-AI Offloading (`کار حجیم با هوش مصنوعی رایگان`)

Blueprints for running high-volume, repetitive tasks (large repo diff audits, batch translation/summarization, bulk extraction, QA passes) via a free or low-cost CLI model orchestrated by a stronger planning/supervision AI.

## 1. When to Suggest / When NOT to Suggest

- **Suggest:** Repetitive or large-volume tasks (dozens to hundreds of files/items) where executing everything directly in a frontier reasoning model is slow or uneconomical.
- **Do NOT suggest:** Small single-file edits, one-shot creative writing, or tiny tasks that finish directly in one turn.

## 2. `/step 03-roadmap` Questions & Settings *(asked only after accepted)*

- **Free/low-cost Layer-1 CLI/model:** e.g., `devin acp --process-model in-process`, free coding CLI, local model endpoint, or **your own CLI / API / MCP worker** *(default: detect installed CLIs from `profile.md`)*.
- **Strong planning / Layer-2 model:** e.g., current AI host model *(default: active session model)*.
- **Estimated item/byte volume & target output format:** e.g., Markdown reports, compact JSON/JSONL, or translation chunks.
- **Proxy requirement:** none vs. HTTP/SOCKS proxy *(see `network-access`; store proxy credentials strictly in `docs/secrets/`)*.
- **Parallel workers (`--workers`):** `1` *(default)* or `N` with isolated `git worktree` per worker.
- **Layer-2 Supervisor wanted?** `yes` / `no` *(default: `yes` for runs expected to exceed ~30 minutes)*.

## 3. Contributed Steps (`docs/steps/<NN>-<slug>.md`)

- **`bulk-plan`:** Split input universe by item count AND byte budget, verify schema, create manifest/packets, run `--dry-run`.
- **`bulk-run`:** Generate project-local stdlib-Python Layer-1 worker (+ optional Layer-2 supervisor), run **few-percent smoke-advance** measuring throughput & ETA before full run, monitor to completion.
- **`bulk-triage` *(optional)*:** Run 3-layer JSON confidence funnel + deterministic coverage/secret/RTL checks.

## 4. Living Docs & Project Paths Created

- Generated scripts live in project-local `tools/` or `layers/<layer>/scripts/` (never inside `modules/`).
- Checkpoints & logs (`state.json`, `supervisor-control.json`, `supervisor-acks.jsonl`, `part-*.md` packets) live in project-natural runtime folders (git-ignored if bulky/ephemeral; outputs mapped in `docs/layers/README.md` when paired with `layered-pipeline`).

## 5. Companion Guides *(read only once activated)*

- [worker-blueprint.md](worker-blueprint.md) — Layer-1 non-interactive worker architecture, splitting, backoff, continuation, worktree isolation.
- [supervisor-blueprint.md](supervisor-blueprint.md) — Optional Layer-2 lingering supervisor, control mailbox, structured actions, future bot webhook note.
- [triage-and-coverage.md](triage-and-coverage.md) — 3-layer JSON `0..100` triage funnel, human labels guide, deterministic coverage/RTL checks.

## 6. Composition Hooks, Risks & Workarounds

- Integrates cleanly as the `bulk-free-ai` executor inside `layered-pipeline` (and inside `repeatable-work` software/MCP pipelines).
- *Parallel shared-repo risk:* Concurrent workers writing or checking out inside a single repo can contend on `.git/index.lock` or alter each other's working tree; *recommended workaround:* give each parallel worker its own detached temporary `git worktree` cleaned up on exit or `Ctrl-C`.
- *CLI/Git permission freedom:* Keep worker CLI/`git` access open as needed — pair freedom with `git worktree` isolation rather than rigid prompt caps.
- *Proxy & secret leak risk:* Logging raw proxy URLs can expose credentials; *recommended workaround:* run a fast connectivity preflight before starting and strip/redact URL credentials from all logs and terminal output.
