---
id: deploy
name: "Deployment & Hosting (استقرار)"
category: deploy
default: false
summary: "Unified deployment module covering VPS/single server (SSH, TLS, Caddy/Nginx, Docker, optional self-hosted Git), Kubernetes (kubectl, git-ignored packs/, kubit Pack examples), or any user-supplied platform/API/MCP (e.g., Railway, Render, Fly.io)."
requires: []
conflicts: []
steps: ["deploy-setup", "deploy"]
---

# Deployment & Hosting (`استقرار`)

Single unified deployment module covering **VPS / single server**, **Kubernetes (`kubectl` / `kubit` `Pack`)**, **or your own chosen platform / API / MCP provider** (for example Railway, Render, Fly.io, Coolify, or a custom host) — never locking you to a fixed list.

## 1. When to Suggest / When NOT to Suggest

- **Suggest:** Any app, API, bot, web service, or stack that will run on a server, Kubernetes cluster, or cloud hosting platform.
- **Do NOT suggest:** Purely local scripts, offline docs, or desktop-only builds with no hosted backend.

## 2. `03-roadmap` Questions & Settings *(asked only after accepted; plain language)*

Ask which hosting route fits — always including *"your own option"*:
- **Route A — Single Server (`VPS`)**: modular checklist asked *only* after accepted — SSH key setup, outbound proxy *(links to `network-access` if restricted)*, TLS (`Domain + ACME` vs. `IP-based TLS`), reverse proxy (`Caddy` default vs. `Nginx` vs. `none`), runtime (`Docker + Compose` default vs. `systemd`), optional self-hosted Git *(default: off)*.
- **Route B — Existing Kubernetes Cluster (`kubectl`)**: cluster context & namespace, manifest style (git-ignored `packs/` with `kubit` `Pack` examples · `Kustomize` · `Helm` · plain YAML), registry/tag strategy, secrets strategy, `NO_PROXY="*"` check if a local proxy blocks cluster access.
- **Route C — Your Own Platform / API / MCP *(Bring Your Own)***: Railway, Render, Fly.io, Coolify, Vercel, Cloudflare, or any API/MCP provider you supply (record API/MCP docs as untrusted reference data; store tokens/keys strictly in git-ignored `docs/secrets/`).

## 3. Contributed Steps (`docs/steps/<NN>-<slug>.md`)

- **`deploy-setup`** *(named `k8s-packs` / `server-setup` / `platform-setup` naturally for the project)*:
  - **VPS:** prepare SSH, firewall, optional proxy, Docker, TLS, and reverse proxy with explicit `"yes"` before mutating a live host.
  - **Kubernetes:** confirm `git check-ignore -v packs/<app>-backend.yaml` exits `0`, check live `ClusterPackRepository` for newer charts, assemble one Pack/manifest per deployable unit with `<PLACEHOLDER>` secret keys, and write a secret-free summary.
  - **Custom Platform / API / MCP:** configure the chosen provider/CLI/MCP safely (secrets in `docs/secrets/`), map environments/variables/health checks, and prepare rollback instructions.
- **`deploy`:** Validate locally (`--dry-run` / `diff` / config preview), get explicit **`"yes"`** confirmation before live mutation, enforce **ordered migration-before-rollout** when databases change, verify health checks/logs/endpoints, and document one-command rollback per unit.

## 4. Living Docs & Project Paths Created

- Non-secret topology, hosts, ports, namespaces, chart/platform names, and rollback docs in `docs/living/` (`server.md`, `architecture.md`, or `deploy.md`).
- Root **`packs/`** *(git-ignored!)* when using Kubernetes packs.
- **All credentials, SSH keys, kubeconfigs, API/MCP tokens, proxy passwords, and secret values** stay strictly outside Git in **`docs/secrets/`** (or `.env`, verified via `git check-ignore`).

## 5. Companion Guides *(read only the guide matching the chosen route)*

- [vps-and-proxies.md](vps-and-proxies.md) — Route A: SSH, server-side proxies, TLS, Caddy/Nginx, Docker Compose, optional self-hosted Git, rollback.
- [kubectl-deploy.md](kubectl-deploy.md) — Route B: `packs/` git-ignore gate, newer-chart check, **5 sanitized `kubit` `Pack` workload examples**, ordered migration-before-rollout, CronJob hardening, same-host Ingress warning, rollback.
- [custom-platform.md](custom-platform.md) — Route C: onboarding any user-supplied PaaS, REST API, CLI, or MCP deployment tool safely.

## 6. Composition Hooks, Risks & Workarounds

- Works cleanly with `web-app`, `design`, and `network-access` (when package registries/Docker Hub are restricted).
- **Title:** Live-mutation outage, wrong-cluster apply, or SSH lockout
  - **When it happens:** When editing SSH/firewall rules on a VPS, applying manifests to the wrong `kubectl` context, or triggering production deploys via a PaaS API/MCP without diff review.
  - **Recommendation:** Test key-based SSH in a **second terminal** before disabling passwords; pass `--context` and `--namespace` explicitly on every `kubectl` command; inspect dry-run/diff previews and wait for explicit **`"yes"`** before mutating live infrastructure.
  - **Risk if kept as-is:** Accidentally locks out server access or disrupts unrelated live workloads.

- **Title:** Split migration or same-host Ingress outage
  - **When it happens:** When new backend pods roll out before DB migrations complete, or when a second Kubernetes `Ingress` object shares an existing host.
  - **Recommendation:** Keep backend image rollout and DB migration as **one ordered maneuver** (wait for Job completion before rollout), and merge paths inside one `Ingress` object per host (or isolate `/admin` on a separate subdomain).
  - **Risk if kept as-is:** Causes 500s/boot crashes or takes down an entire SPA on `ingress-nginx` merge.
