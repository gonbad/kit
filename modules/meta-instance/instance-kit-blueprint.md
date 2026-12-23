# Hybrid Instance Kit Blueprint

Authoritative starting default for building `deliverables/instance-kit/`. Every default is customizable via Informed Override.

## 1. Standard Layout (`deliverables/instance-kit/`)

```text
deliverables/instance-kit/
├── .gitignore                        ← Excludes docs/secrets/, *.local.md, .env*, caches,
│                                       assets/binaries/* (!README.md), while assets/manifest.json stays tracked
├── README.md                         ← Instance Kit version: X.Y.Z, purpose, custom commands
├── AGENTS.md / CLAUDE.md / GEMINI.md ← Byte-identical host entry pointers
├── .claude/commands/<step>.md        ← Custom Two-Boundary step commands (direct-start)
├── .opencode/commands/<step>.md      ← Byte-identical copies
├── .agents/skills/<step>/SKILL.md    ← Byte-identical copies
├── docs/
│   ├── constitution/protocol.md      ← Adapted Shared Core Protocol (maps Instance paths: docs/profile.md, docs/status.md, docs/runs/, custom step commands)
│   ├── commands/<step>.md            ← Canonical custom step commands (YAML name + description)
│   ├── profile.md                    ← Baked-in languages + inherited operator capabilities
│   ├── status.md                     ← Stamped slug, kit version, source path, Step Rail
│   ├── instance-feedback.md          ← Secret-free structured feedback template
│   └── runs/README.md                ← Append-only per-step analysis, feedback & Build Journals
├── assets/
│   ├── rules.md                      ← Compiled Master Rules / Checklist
│   ├── tests/                        ← Optional verification specs & behavioral runners
│   ├── tools/                        ← Optional helper scripts
│   ├── manifest.json                 ← Optional binary inventory (versioned name + SHA-256)
│   └── binaries/                     ← Optional git-ignored heavy models/datasets (+ README.md)
├── input/README.md                   ← Clean concrete input drop folder
└── deliverables/README.md            ← Clean-room output folder
```

## 2. Five Mandatory Invariants

1. **Direct-Start (baked-in onboarding):** Bake default languages and operator capabilities into `docs/profile.md`. Spawned Instances start directly at custom Step 1 with no onboarding/language-setup command.
2. **Two-Boundary Step Rule (`قاعده دو مرز گام`) & Safe Re-Runs:** Create a new custom slash command **whenever** a step requires either a **Human Verification Gate** or a **Model / Execution-Mode Switch**. Re-runs append new `NN-<step>-*.md` files inside `docs/runs/`. Always end with a final wrap-up step (e.g., `/wrap`) writing the final report, populating secret-free `docs/instance-feedback.md`, updating `docs/status.md` (`Status: completed`), and committing `Source: assistant`.
3. **5-Host Collision Watchlist (33 high-risk built-in names):** Keep custom commands lowercase kebab-case, omit any onboarding/setup command, mirror byte-identically across all 4 hosts, and check against Claude Code, Codex CLI, Codex Desktop, OpenCode, and Antigravity — avoiding:
   ```text
   plan, review, run, verify, design, feedback, update, clean, init, status, diff,
   export, reset, resume, share, stop, tasks, undo, help, new, debug, fork, loop,
   schedule, voice, model, context, compact, clear, config, cost, login, logout
   ```
4. **Full Shared Core Protocol:** Embed verbatim `NN-user-message.md` capture, secret redaction, numbered review rounds with `COMMENT:` reconciliation & strict No-Jumping, Informed Override, silent local Git (`Source: user` / `Source: assistant`), durable Markdown Build Journal, and clean-room `deliverables/`.
5. **Structured Secret-Free `docs/instance-feedback.md`:** Include sections for (1) Uncovered Rules & Edge Cases, (2) Step/Gate/Switch Friction, (3) Verification & Quality Findings, (4) Asset/Model/Script Issues, and (5) Cleanliness Guarantee (`Confirmed free of secrets, API keys, tokens, personal local paths, and raw private credentials: yes | pending`).
