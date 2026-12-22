---
id: server-infra
name: "Server Infra & Proxies (زیرساخت سرور و پروکسی)"
category: infra
default: false
summary: "Modular VPS sub-toggles (asked only after accepted): SSH, HTTP/HTTPS/Xray proxies, TLS, Caddy/Nginx, Docker, optional self-hosted Git."
requires: []
conflicts: []
steps: ["server-setup", "deploy-vps"]
---

# Server Infra & Proxies (`زیرساخت سرور و پروکسی`)

Modular VPS provisioning, proxy configuration, TLS, reverse proxy, Docker Compose, and deployment blueprints.

## 1. When to Suggest / When NOT to Suggest

- **Suggest:** Self-hosted VPS apps, APIs, bots, proxies, or services running outside a pre-managed Kubernetes cluster.
- **Do NOT suggest:** Static local outputs, pure docs, or projects deploying exclusively to managed PaaS / existing Kubernetes (`k8s-deploy`).

## 2. `/step 03-roadmap` Questions & Settings *(CONDITIONAL — asked ONLY after user accepts `server-infra`)*

Present this checklist **only once the user explicitly enables `server-infra`**:
- [ ] Passwordless SSH key setup & hardening *(default: ask)*
- [ ] HTTP/HTTPS/Xray proxies *(default: off unless needed for reachability)*
- [ ] TLS strategy: `Domain + ACME/Let's Encrypt` vs. `IP-based TLS (no domain)`
- [ ] Reverse proxy: `Caddy` *(default)* vs. `Nginx` vs. `none`
- [ ] Container runtime: `Docker + Compose` *(default)* vs. `systemd / bare process`
- [ ] Optional self-hosted Git server *(**default: off** unless explicitly toggled on)*

## 3. Contributed Steps (`docs/steps/<NN>-<slug>.md`)

- **`server-setup`:** Prepare SSH, firewall, optional proxies, Docker, TLS, and reverse proxy with explicit `"yes"` confirmation before mutating a live host.
- **`deploy-vps`:** Deploy app services, verify health checks & TLS, record non-secret ports/domains in `docs/living/`, document rollback.

## 4. Living Docs & Project Paths Created

- Non-secret topology/ports/service names in `docs/living/server.md` (or `architecture.md`).
- **ALL credentials, SSH private key paths, server IPs/passwords, proxy URLs, and tokens** stay strictly inside git-ignored **`docs/secrets/`** (owner-only permissions, verified via `git check-ignore`).

## 5. Companion Guides *(read only once activated)*

- [vps-and-proxies.md](vps-and-proxies.md) — Modular checklist covering SSH, proxies, TLS, Caddy/Nginx, Docker, optional self-hosted Git, and rollback notes.

## 6. Composition Hooks, Risks & Workarounds

- Composes cleanly with `web-app` (replacing or complementing `k8s-deploy`).
- *Live-mutation & lockout risk:* Editing SSH config, firewall rules, DNS, or reverse proxies can lock you out or take live services offline; *recommended workaround:* test key-based SSH in a **second terminal session** before disabling password auth, back up active configs before editing, and confirm `"yes"` before applying live changes.
