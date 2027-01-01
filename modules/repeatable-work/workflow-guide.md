# Repeatable Work Guide (`workflow-guide.md`)

## Path A — You Have NOT Completed One Run Yet

1. Define the concrete input and desired final output for **one** real example.
2. Execute the task end-to-end inside this project using plain steps and notes (ignoring repeatability for now).
3. Record real pain points, edge cases, manual checks, and intermediate artifacts as they happen.
4. Once that single run finishes cleanly, decide whether repeating it justifies building software (Path B).

## Path B — You Have Already Completed One Run End-to-End

1. **Map the proven workflow:** Distill exact stages, data entities, human review gates, long-running steps, and pass/fail checks from the completed reference run (placed in `imports/` or referenced by local path).
2. **Choose the right software shape** *(always include "your own option")*:
   - **Shared backend + Web UI + MCP server** *(great for human review pages plus AI-assisted ad-hoc actions)*.
   - **CLI / worker engine + MCP server** *(great for fast developer-driven pipelines)*.
   - **Background agent / API service + MCP server** *(great for scheduled or event-driven runs)*.
3. **Design instances as data or folders:**
   - Use database tables for linked state (runs, items, issues, reviews, test cases, logs).
   - Use folders under `deliverables/<run-slug>/` when outputs are human-readable documents, media, or exported packages.
4. **Long-running job UX:** Require explicit `Start` confirmation for heavy jobs with editable defaults (batch size, worker choice, pause/delay, concurrency limit), and display live percentage progress, elapsed time, and ETA.
5. **Dual-role AI separation (when workers are used):** Clearly separate the **Assistant AI** (maintains the tool, handles exceptions via MCP) from any **Worker AI** (executes bounded deterministic prompts with zero repo confusion, clean retry/cooldown, and quota failover).
6. **Non-empty migration (when replacing manual scripts/files):** Build a read-only dry-run importer verifying counts and relationships before freezing the old run and cutting over.
