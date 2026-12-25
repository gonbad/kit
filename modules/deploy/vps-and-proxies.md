# Modular VPS, Proxy, TLS & Deployment Guide

Enable only the toggles selected in `docs/living/config.md` *(for dev-machine sanction-bypass, VLESS, Shecan Pro DNS, or domestic package mirrors, see the `network-access` module)*. Store **zero** server passwords, tokens, private keys, or raw proxy credentials in tracked docs — keep them strictly in git-ignored `docs/secrets/` (owner-only permissions, `chmod 600` on keys/files).

## 1. Passwordless SSH Key Setup & Hardening *(toggle)*
- Generate a dedicated Ed25519 key pair distinct from any GitHub key (`ssh-keygen -t ed25519`).
- Copy public key via `ssh-copy-id` and verify login works in a **second independent terminal session**.
- Only *after* confirming key login, consider disabling `PasswordAuthentication` and tightening firewall rules (`ufw allow OpenSSH` before `ufw enable`).
- *Risk & workaround:* Misconfigured `sshd_config` or `ufw` causes lockout; keep the original SSH session open until the new login succeeds, and keep console/VNC recovery credentials ready.

## 2. HTTP / HTTPS / Xray Proxies *(toggle)*
- Keep inbound/outbound proxy URLs, UUIDs, and auth strings exclusively in `docs/secrets/` or `.env` (git-ignored).
- Run a quick reachability test (`curl -fsSLI --max-time 8 <url>`) confirming upstream access; strip/redact `user:pass@` from logs and shell history.
- Scope proxy environment variables (`HTTP_PROXY`, `HTTPS_PROXY`, `NO_PROXY=localhost,127.0.0.1,::1`) cleanly to services needing them.

## 3. TLS Strategy *(toggle: Domain vs. IP-Based)*
- **Domain + ACME / Let's Encrypt *(preferred with domain)*:** Point DNS `A`/`AAAA` records, open ports `80`/`443`, let Caddy (automatic) or Certbot/Nginx issue and auto-renew certs.
- **IP-based TLS *(no domain)*:** Use short-lived IP certificates where supported by the ACME CA or a pinned local/self-signed CA distributed explicitly to clients; document client trust steps honestly.

## 4. Reverse Proxy (`Caddy` or `Nginx`) *(toggle)*
- **Caddy *(simple default)*:** Minimal `Caddyfile` with automatic HTTPS, security headers, compression, and upstream health checks.
- **Nginx:** Explicit server blocks, TLS cipher config, proxy headers (`Host`, `X-Forwarded-For`, `X-Forwarded-Proto`), WebSocket upgrade headers, and `nginx -t` syntax test before `systemctl reload nginx`.

## 5. Docker + Compose *(toggle)*
- Pin major image tags, run containers non-root where practical, bind internal app ports to `127.0.0.1` behind the reverse proxy, configure healthchecks and `restart: unless-stopped`, persist named volumes, and document backup/restore commands.
- Inject runtime secrets via git-ignored `.env` files (`chmod 600`), never baked into `Dockerfile` layers.

## 6. Optional Self-Hosted Git Server *(default: off)*
- Enable **only** when explicitly toggled on in `/step 03-roadmap` (for example, lightweight Forgejo/Gitea container behind TLS, SSH port separated from host SSH, scheduled volume backups). Verify backup/restore once before relying on it.

## 7. Pre-Mutation Confirmation, Bring Your Own & Rollback
- Prefer a custom reverse proxy, container tool, or hosting workflow? Record it cleanly under Route C (`custom-platform.md`) using the same secret-hygiene and confirmation rules.
- Before applying live host edits, summarize exact commands, affected ports/services, and rollback command; wait for explicit `"yes"` unless pre-authorized in `docs/living/method/conventions.md`.
