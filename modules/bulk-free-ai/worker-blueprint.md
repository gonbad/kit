# Layer-1 Bulk Worker Blueprint

Pure-Markdown blueprint for generating a **resumable, non-interactive stdlib-Python worker** inside your project (zero executable scripts ship inside `modules/`).

## 1. Execution & Prompt Isolation

- **Direct streaming protocol:** Prefer direct non-interactive streaming protocols (for example, `devin acp --process-model in-process` over JSON-RPC stdio) so structured tool events, writes, and errors are observable reliably without screen-scraping TUIs.
- **Isolated empty temp `cwd`:** Launch each worker subprocess with its working directory set to an empty OS temporary folder (e.g., `tempfile.TemporaryDirectory()` / `/tmp/`, passing absolute paths to target inputs/packets). This keeps repo-level `AGENTS.md`/`CLAUDE.md`/`GEMINI.md` instructions from polluting bulk worker prompts or wasting context.

## 2. Dual Splitting (Item Count + Byte Size)

Large files break weak-model context windows silently. Split along **both** dimensions:
- **Module/batch target:** Keep logical units around `<= 70 KB` (or smaller for tighter context limits).
- **Packet chunks:** Split oversized diffs, logs, or documents into ordered `part-01.md`, `part-02.md`, … packets capped around **`<= 16 KB` / `320 lines`** per packet.
- **Bulky static/generated assets:** Summarize binary, vendor, or lockfile diffs deterministically (file path, line counts, asset type, SHA change) while preserving the full file list so nothing vanishes silently from coverage audits.

## 3. Resilience, Backoff & Continuation Defaults

- **Exponential backoff with jitter:** On HTTP 429 / transient rate limits or network drops, back off exponentially with `±15%` jitter up to `7200s` (2 hours) and share backoff timestamps across parallel workers.
- **Idle timeouts:** Disable aggressive `--idle-timeout` cutoffs by default while a worker is emitting large `write` payloads (rely on hard wall-clock/retry caps and Layer-2 inspection instead).
- **In-session continuation:** On `EmptyResponse` (e.g., error `-32021`), `max_tokens`, or missing target output file, send a continuation turn inside the same session (up to **4 turns**), followed by a soft `finalize-nudge` asking the worker to flush completed results to disk.
- **Retry ceiling:** Default `--max-passes 3` per unit; mark persistent failures honestly in `state.json` for strong-AI review or manual retry.

## 4. State, Smoke-Advance & Progress UX

- **Atomic `state.json`:** Write to a temp file and `os.replace()` atomically after every item update so kills or power loss never corrupt progress.
- **`--dry-run` mode:** Print exact packet counts, byte sizes, estimated turns, and planned output paths before spending any quota.
- **Few-percent smoke-advance before handoff:** Always run a tiny slice (e.g., 1–3% or 2–5 representative units), inspect output format/quality, measure real tokens/sec or items/min, and report realistic ETA before launching the full unattended run.
- **Pinned live progress bar:** Display `[done/total | active | failed | backoff | ETA]` cleanly on one pinned terminal line (or append structured milestones to a log file when detached).

## 5. Parallelism, CLI Freedom & Connectivity Risks (Workarounds)

- **Parallel `--workers` & `.git/index.lock` risk:** Multiple workers modifying or checking out inside one repository contend on `.git/index.lock` and interfere with each other's files. *Recommended workaround:* spawn each parallel worker inside a detached temporary **`git worktree`** (created from the target commit/ref and removed in `try/finally` plus `SIGINT`/`SIGTERM` handlers).
- **CLI/`git` freedom:** Allow workers whatever CLI and `git` commands the task legitimately needs — isolate blast radius with `git worktree` and read-only target snapshots rather than brittle command blocklists.
- **Proxy preflight & URL redaction:** Run a lightweight connectivity check before launching a long batch; always scrub `scheme://user:pass@host` credentials from printed commands, tracebacks, and log files.
