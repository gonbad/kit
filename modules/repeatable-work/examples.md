# Repeatable Work Examples (`examples.md`)

Three sanitized patterns showing how a single completed run becomes reliable software + MCP tools:

## 1. Recurring Codebase / Spec Synchronization Tool
- **First run:** Completed manually/with scripts once to discover the real diff noise, review gates, bug categories, and QA traps.
- **Software + MCP:** One backend + SQL database storing runs, extracted items, bugs, checklists, and QA scenarios; a Web UI for operator review forms; and an MCP server letting the Assistant AI query state and handle exceptions.
- **Instances:** Rows in the database linked by foreign keys (plus exported summaries in `deliverables/`).

## 2. Batch Media / Audio Processing Pipeline
- **First run:** One sample clip processed end-to-end with verified output quality and measured GPU runtime.
- **Software + MCP:** Python CLI + job queue + optional MCP wrapper exposing `enqueue`, `status`, `inspect_output`, and `export`.
- **Instances:** One database job record and one output folder `deliverables/runs/<slug>/` per media batch.

## 3. Recurring Compliance / Quality Audit
- **First run:** One client/repo audited end-to-end, producing a verified checklist and sample report.
- **Software + MCP:** Web dashboard + rule evaluator + MCP tool allowing the assistant to submit findings, request human verdicts, and export clean Markdown/HTML reports.
- **Instances:** Database audit records plus exported client report folders under `deliverables/reports/<slug>/`.
