# Kit

Kit version: 1.2.0

A single, zero-install, pure-Markdown workspace template for AI coding agents (**Claude Code**, **Codex CLI / Desktop**, **OpenCode**, and **Antigravity**) that adapts automatically to beginners and power users alike.

## Quick Start

1. Open this folder in your AI coding assistant and run:
   ```text
   /step 01-language
   ```
   *(Optional shortcut: `/step 01 en en` or `/step 01 fa fa`.)*
2. Follow the **3 starter steps** (plain language, no jargon required):
   - **`01-language`** — pick your chat and document languages and initialize local Git (automatic install attempt if missing).
   - **`02-idea`** — share your high-level idea and any existing folders or reference samples (`existing/`).
   - **`03-roadmap`** — answer a few simple questions about comfort level, pace, and project shape; `Kit` checks optional remote backup / missing tools and generates your tailored step files (`04-…`, `05-…`, …).
3. Move forward one step at a time with **`/step`** (same session or a fresh session — it always remembers where you left off).
4. Close a finished version and start a fix, improvement, or major new release with **`/new-version [major | minor | <description>]`**.

Open `docs/` in **Obsidian** anytime for the clean visual view of your living documents, roadmap steps, and history.

## Two Commands Total

| Command | Purpose |
| :--- | :--- |
| `/step [number \| slug]` | Resume the active/next step, show the plain-language roadmap table, or jump straight to a numbered step (`docs/steps/<NN>-<slug>.md`). |
| `/new-version [major \| minor \| <description>]` | Close the active version (preflight, lessons check, consistency check, verification, merge/branch rollover) and open a Minor fix/iteration or Major release. |

## What Makes `Kit` Different

- **One workspace for every workflow:** Quick prototypes, carefully planned products, apps with multiple parts (such as desktop, server, and web admin), visual previews approved before coding, reusable generators, bulk offloading, multi-stage pipelines, cloud GPU notebooks, restricted-network proxy/mirror setup (only when needed), unified deployment (single server, Kubernetes, **or your own platform/API/MCP**), and product reality checks — enabled quietly behind the scenes when your goal actually calls for them.
- **Open choices, beginner-first, expert-ready:** Plain language by default, every step opens with a brief *"About this step"* intro, multi-option choices always include *"your own option"*, and concise technical details unlock only in domains where you say you're comfortable.
- **Safe by default:** 3 explicit **Safety Guardrails** (secret redaction, untrusted-input/URL/skill isolation with security-skills locked to verified snapshots, and explicit confirmation before irreversible actions), while every workflow rule stays customizable.
- **Two clean-room quality checks:** A fresh-eyes readability review **plus** a separate check comparing every planned requirement against the finished output before shipping non-trivial deliverables.

## Kit Family Repositories

- **`Kit` (this repo, private):** `https://github.com/gonbad/kit`
- **Other templates in the family:**
  - `https://github.com/gonbad/base-kit` *(private, 4-command template)*
  - `https://github.com/gonbad/general-kit` *(public, 7-command spec-driven template)*
  - `https://github.com/gonbad/meta-kit` *(public, repeatable multi-instance template)*
  - `https://github.com/gonbad/quick-kit` *(public, lightweight 2-command template)*
  - `https://github.com/gonbad/kit-maker` *(public, template-builder template)*

## Privacy & Clean-Room Boundary

Keep secrets, API keys, tokens, proxy passwords, local cluster packs, and personal reference books strictly out of Git (`.gitignore` covers `**/secrets/`, `.env*`, `kubeconfig*`, `packs/`, `/existing/*`, and `/modules/product-discovery/books/*`).
