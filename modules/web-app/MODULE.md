---
id: web-app
name: "Multi-Component App & Web Pipeline"
category: domain
default: false
summary: "App pipeline handling single web apps OR multi-component systems (desktop + API gateway + web admin) with .gitignore/.env* hygiene."
requires: []
conflicts: []
steps: ["web-prd", "web-data", "web-ux", "web-arch", "build", "web-verify"]
---

# Multi-Component App & Web Pipeline

Composable spec-to-verify pipeline for websites, SaaS portals, API backends, **and multi-component products** (for example: Desktop Client + Central API Gateway + Web Admin Panel).

## 1. When to Suggest / When NOT to Suggest

- **Suggest:** Web apps, dashboards, API-backed products, desktop apps with web UIs, or multi-surface software systems.
- **Do NOT suggest:** CLI-only utilities, data/ML batch jobs without a UI, or pure prose deliverables.

## 2. `03-roadmap` Questions & Settings *(asked once accepted; plain language)*

- **Surfaces / components:** Single app (`deliverables/app/`) **OR multi-component** — explicitly list every surface (e.g., Desktop client, API/gateway server, Web admin panel) and confirm **one monorepo** (`deliverables/app/apps/{desktop,api,admin}/`) vs. **separate folders** (`deliverables/{desktop,api,admin}/`) and whether each shares this repo or uses separate Git repos/submodules.
- **Scope:** frontend-only · full-stack API + DB · multi-component system.
- **Audience direction:** LTR · RTL (e.g., Persian) · bilingual (ask per surface — e.g., admin Persian RTL, client bilingual!).
- **Paired capabilities:** `design` *(strongly recommended with explicit pre-code preview guarantee!)*, `deploy` *(VPS, Kubernetes, or your own platform/API/MCP)*, `network-access` *(when package registries are restricted)*.
- **Your own option:** Allow custom frameworks, layouts, or toolchains supplied by the user — confirm any trade-offs once plainly.

## 3. Contributed Steps (`docs/steps/<NN>-<slug>.md`)

- **`web-prd` → `web-data` → `web-ux` → `web-arch`:** Focused living specs under `docs/living/product/` (replacing generic `pacing` `specs`; skipping/combining freely on `fast` pace).
- **`build`** *(`fresh_session: true`; optionally split per component like `build-api`, `build-admin`, `build-desktop` for smaller checkpoints)*: Clean-room build honoring ignore-file hygiene and HTML Ground Truth when `design` is active.
- **`web-verify`:** Agreed automated/visual checks plus any optional build verification configured in `docs/living/preferences.md`.

## 4. Living Docs & Project Paths Created

- `docs/living/product/{prd,data-model,ux,architecture}.md`.
- `deliverables/app/` (or confirmed multi-component folders — keeping app-owned docs inside each app's `docs/`).

## 5. Companion Guide

- [web-pipeline.md](web-pipeline.md) — Step-by-step multi-component specs, `.gitignore`/`.env*` hygiene, RTL checks, build & verification.

## 6. Composition Hooks, Risks & Workarounds

- Inserts `design` **strictly before** every UI build step when `design` is active; wires `network-access` early when registries are blocked; appends `deploy` steps after `web-verify`.
- *Scope-drift risk:* Assuming one folder for a 3-part system tangles specs and builds; *workaround:* confirm exact component folders and per-surface audience languages during `03-roadmap`.
