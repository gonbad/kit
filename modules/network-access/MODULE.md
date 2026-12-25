---
id: network-access
name: "Network Access & Package Mirrors (گذر از تحریم و دسترسی شبکه)"
category: network
default: false
summary: "Detects blocked pip/npm/Docker/GitHub access in 03-roadmap and configures HTTP/SOCKS proxy, VLESS/Xray client, Shecan Pro DNS, dated domestic mirrors fallback (TLS on), or your own option."
requires: []
conflicts: []
steps: ["network-access"]
---

# Network Access & Package Mirrors (`گذر از تحریم و دسترسی شبکه`)

Detects restricted access to package registries and container hubs (`pypi.org`, `registry.npmjs.org`, `registry-1.docker.io`, `github.com`) and sets up the safest working path — **skipping quietly whenever everything is already reachable**.

## 1. When to Suggest / When NOT to Suggest

- **Suggest (automatically in `03-roadmap`):** Whenever `docs/living/profile.md` shows timeouts, connection resets, or `403` responses on any registry the project actually needs (`pip`/`PyPI`, `npm`, `Docker Hub`, `GitHub`).
- **Do NOT suggest:** When all needed endpoints return normal reachability, or for purely offline/local Markdown projects.

## 2. `03-roadmap` Questions & Settings *(asked only when restricted)*

Ask in plain language which route the user prefers (ordered fallback ladder):
1. **HTTP / HTTPS / SOCKS proxy** (user supplies endpoint; credentials strictly in git-ignored `docs/secrets/`).
2. **VLESS / Xray client** (check if already installed; install only after explicit `"yes"`; link/config strictly in `docs/secrets/`).
3. **Sanction-bypass DNS** (`Shecan` — noting **Shecan Pro** / organizational plans; free tier availability may change — explicit `"yes"` before editing system DNS).
4. **Last-resort fallback: domestic mirrors** (`npm`, `pip`/`PyPI`, `Docker` — see dated `2026-12-25` candidate list in [mirrors-and-proxies.md](mirrors-and-proxies.md); test live reachability & quota first, keeping **TLS verification enabled**).
5. **Your own option** *(corporate proxy, private Nexus/Artifactory, custom VPN/tunnel, or custom mirror URL)*.

## 3. Contributed Steps (`docs/steps/<NN>-<slug>.md`)

- **`network-access`:** Run live reachability checks for only the needed registries, configure the user-approved option (scoped per project/tool where possible, credentials strictly in `docs/secrets/`), re-test downloads honestly, and record non-secret active configuration in `docs/living/profile.md`.

## 4. Living Docs & Project Paths Created

- Non-secret reachability results and active mirror/proxy mode (zero URLs containing credentials!) in `docs/living/profile.md`.
- **All proxy URLs with credentials, VLESS URIs, Xray client configs, and Shecan Pro credentials** stay strictly inside git-ignored **`docs/secrets/`** (owner-only permissions, `chmod 600`).

## 5. Companion Guide *(read only once activated)*

- [mirrors-and-proxies.md](mirrors-and-proxies.md) — Reachability probes, scoped HTTP/SOCKS setup, VLESS/Xray client steps, Shecan Pro DNS guidance, dated `2026-12-25` domestic mirror candidate list (TLS on by default), and bring-your-own option.

## 6. Composition Hooks, Risks & Workarounds

- Runs right after `03-roadmap` (before installs, container builds, or `deploy`). Reused automatically by `web-app`, `colab`, `bulk-free-ai`, and `deploy` when network access is restricted.
- **Title:** Third-party mirror trust, quota churn, and TLS downgrade risk
  - **When it happens:** When switching `pip`, `npm`, or `Docker` to domestic mirrors whose snippets suggest disabling TLS checks (`strict-ssl false` or `insecure-registries`) or whose free tiers impose per-IP quotas.
  - **Recommendation:** Test HTTPS reachability and current quota status live, keep TLS verification **enabled** by default, warn once before switching global registries, and obtain explicit `"yes"` (allow disabling TLS only under an Informed Override).
  - **Risk if kept as-is:** Disabled TLS exposes downloaded packages and container images to tampering, and unverified mirrors break builds mid-way.

- **Title:** Credential leakage in proxy URLs or VLESS configs
  - **When it happens:** When pasting authenticated proxy endpoints or VLESS share links into tracked notes, shell commands, or logs.
  - **Recommendation:** Store raw values solely in git-ignored `docs/secrets/` (or `.env`, verified via `git check-ignore`) and redact `user:pass@` or UUIDs from all docs and terminal output.
  - **Risk if kept as-is:** Exposes private proxy/tunnel credentials in Git history or chat logs.
