---
id: repeatable-work
name: "Repeatable Work (کار تکرارشونده)"
category: lifecycle
default: false
summary: "Run a recurring task once end-to-end first; once proven, build software/code (with an MCP server) where each instance is database records or deliverables/ folders."
requires: []
conflicts: []
steps: ["first-run", "workflow-app-spec", "build-workflow-tool"]
---

# Repeatable Work (`کار تکرارشونده`)

Helps users turn recurring, repeatable tasks into reliable, maintainable software driven by both humans and AI assistants.

## 1. The First Question (Always Ask Before Designing Automation)

> **"Have you already completed this task once end-to-end?"**

- **If NO (never completed once):** Set repeatability aside completely for now. Focus on completing **one single run end-to-end** inside this project so real steps, data shapes, exceptions, and quality gates surface naturally. Revisit automation only after that real run succeeds.
- **If YES (pointing to a completed prior project):** Help design and build **dedicated software/code** tailored to the task — such as a web app, CLI tool, background agent, or API service — **paired with an MCP server** so the AI assistant can drive the exact same workflow step-by-step alongside human operators.

## 2. How Each Instance Lives

- Keep every repeated run (**instance**) inside the single system you built:
  - **Structured runs:** Records in the application's database (with full status, history, checkpoints, and links between inputs, findings, and outputs).
  - **Document/file runs:** Numbered folders inside `deliverables/<instance-slug>/` generated and tracked by the software or MCP tools.
- One shared source of truth avoids split copies and manual drift between tools, rules, and completed runs.

## 3. Companion Guides *(read only once activated)*

- [workflow-guide.md](workflow-guide.md) — First-run path vs. software + MCP architecture, progress/ETA UX for long runs, and migrating a completed prior run.
- [examples.md](examples.md) — Sanitized examples across media processing, periodic audits, and serialized publishing.

## 4. `03-roadmap` Questions *(asked only after accepted)*

- **Prior completion:** Have you completed at least one real run end-to-end?
- **Primary interface(s):** Web app + MCP server, CLI + MCP server, agent + MCP server, or your own preferred shape?
- **Instance storage:** Database records, folders under `deliverables/`, or a hybrid of both?

## 5. Composition Hooks, Risks & Workarounds

- Combines smoothly with `web-app`, `bulk-free-ai`, `layered-pipeline`, and `colab` when automated runs involve large batches, multi-stage DAGs, or remote GPUs.
- *Premature-automation risk:* Designing software before finishing one real run locks in guessed steps. *Recommended workaround:* always finish one manual/assisted run end-to-end first and record real edge cases before specifying the tool.
