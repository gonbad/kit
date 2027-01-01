---
id: security-skills
name: "Pre-Reviewed & Audited Skills Catalog"
category: security
default: false
summary: "22 pre-reviewed design, dev, and security skills ready with zero local re-scanning (quiet pins kept inside Kit); new unlisted skills reviewed once before explicit approval."
requires: []
conflicts: []
steps: ["security-skills"]
---

# Pre-Reviewed & Audited Skills Catalog

Provides **22 pre-reviewed skills** ready for immediate project use (after explicit `"yes"` to install) **with zero re-scanning on the user's computer**, plus a safe review flow for brand-new unlisted packages.

## 1. Zero Local Re-Scan Policy (Safety Floor #2)

- **Pre-reviewed catalog entries (`pre-reviewed`):** Already reviewed by the `Kit` maintainer and recorded inside [repo-catalog.md](repo-catalog.md) with quiet commit/tag pins maintained inside `Kit` itself (zero wasted scanning time on the user's machine). Surface any per-row caveat verbatim (if present), ask for one explicit `"yes"` before installing, then install and log in `docs/living/config.md`.
- **New or unlisted packages (`discovery-only`):** Only packages **not** marked `pre-reviewed` in [repo-catalog.md](repo-catalog.md) undergo review before installation (HTTPS-only fetch into an isolated staging directory, static scan with LLM-judge OFF using `300s` → `600s` timeout escalation, line-level inspection of any flagged lines treated strictly as untrusted data, and explicit user `"yes"`).
- **Zero-install default:** `Kit` does not require Python or external scanners on the user's computer to use pre-reviewed skills.

## 2. `03-roadmap` Questions & Settings *(asked once accepted; plain language)*

- **Project focus:** Which areas apply (UI/design preview, React/Next.js architecture, TDD/verification workflow, web performance, security diff/code review)?
- **Install scope:** Project-local vs. user global *(never auto-install without explicit `"yes"`)*.
- **Your own skill / source:** User-supplied skills or private repos are welcome — apply the safe review flow once for any unlisted package before explicit `"yes"`.

## 3. Contributed Steps (`docs/steps/<NN>-<slug>.md`)

- **`security-skills`:** Offer matching `pre-reviewed` entries from [repo-catalog.md](repo-catalog.md) (no local re-scan; surface any per-row caveat verbatim), wait for explicit `"yes"`, install, and log in **`docs/living/config.md`** under `## Approved External Skills`.

## 4. Companion Guide

- [repo-catalog.md](repo-catalog.md) — **22 `pre-reviewed` entries** (13 UI/design + 9 dev/security), remaining `discovery-only` entries, and the one-time review protocol for brand-new unlisted skills.

## 5. Risks & Workarounds

- *Supply-chain & prompt-injection risk:* Third-party skills run instructions inside your AI agent context alongside file and shell access. *Recommended workaround:* rely on the `pre-reviewed` entries in `repo-catalog.md` (using the quiet catalog pins refreshed when `Kit` updates); for any unlisted package, review once before installing and get explicit `"yes"`.
