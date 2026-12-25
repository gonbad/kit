# Network Access, Proxies, VLESS, DNS & Domestic Mirrors Guide

Use this guide **only** when `docs/living/profile.md` shows blocked, `403`, or timed-out access to needed registries (`pypi.org`, `registry.npmjs.org`, `registry-1.docker.io`, `github.com`). Store **zero** passwords, tokens, authenticated proxy URLs, VLESS URIs, or subscription keys in tracked docs — keep them strictly in git-ignored `docs/secrets/` (`chmod 600`).

## 1. Quick Reachability Probe *(Non-Destructive)*

Test only the endpoints the project actually uses (replace nothing sensitive; never print credentials):

```bash
for url in https://pypi.org/simple/ https://registry.npmjs.org/ https://registry-1.docker.io/v2/ https://github.com/; do
  code="$(curl -sS -o /dev/null -w '%{http_code}' --max-time 8 "$url" 2>/dev/null || true)"
  [ -z "$code" ] || [ "$code" = "000" ] && code=ERR
  echo "$url -> $code"
done
```

*(Note: `registry-1.docker.io/v2/` normally returns `401` when reachable; timeouts, resets, or `403` indicate restriction.)*

## 2. Option 1 — HTTP / HTTPS / SOCKS Proxy

- Save raw proxy URI (with credentials, if any) strictly in git-ignored `docs/secrets/proxy.env` (`chmod 600`).
- Scope variables cleanly to the command or shell session needing them (avoid breaking local cluster calls — keep `localhost,127.0.0.1,::1` in `NO_PROXY`):
  ```bash
  export HTTP_PROXY="<from docs/secrets>"
  export HTTPS_PROXY="<from docs/secrets>"
  export NO_PROXY="localhost,127.0.0.1,::1"
  ```
- Re-run the quick reachability probe and redact credentials from any logged output.

## 3. Option 2 — VLESS / Xray Client

- Check whether a client (`xray`, `sing-box`, `v2ray`, or an existing local desktop client port) is already installed.
- If missing, explain the client choice and obtain explicit **`"yes"`** before installing from an official HTTPS source.
- Keep the VLESS link and generated client JSON config strictly inside git-ignored `docs/secrets/` (`chmod 600`).
- Expose a local SOCKS5/HTTP inbound (e.g., `127.0.0.1:<port>`), start it for the active session, wire `HTTP_PROXY`/`HTTPS_PROXY` (or `ALL_PROXY=socks5h://127.0.0.1:<port>`) per Option 1, and verify registry reachability.

## 4. Option 3 — Sanction-Bypass DNS (`Shecan` / `Shecan Pro`)

- **Shecan** (`https://shecan.ir`): Widely used Iranian developer DNS service; **note that organizational / `Shecan Pro` plans exist** and free public availability may change over time.
- Keep any `Shecan Pro` account credentials/keys in `docs/secrets/`.
- **Explicit `"yes"` required before modifying system DNS** (`/etc/resolv.conf`, `systemd-resolved`, NetworkManager, or Docker DNS). Record the previous DNS settings first so reverting takes one command.

## 5. Option 4 — Last-Resort Fallback: Domestic Iranian Mirrors *(Candidate List Dated `2026-12-25`)*

Use domestic mirrors **only** when direct access, proxy, VLESS, and DNS options are unavailable. Because availability and free-tier quotas change frequently (for example, Runflare enforces per-IP free request quotas / paid plans), **always test live HTTPS reachability, verify current quota terms, keep TLS verification enabled by default, and confirm `"yes"` before changing global package-manager configs**.

### Docker Hub Mirrors
- **Liara:** `https://docker-mirror.liara.ir`
- **Runflare:** `https://mirror-docker.runflare.com` *(check per-IP free quota / paid plan)*
- **ArvanCloud:** `https://docker.arvancloud.ir`
- **Docker.ir:** `https://registry.docker.ir`

Example project/host config (`/etc/docker/daemon.json` — back up first, restart Docker only after `"yes"`):
```json
{
  "registry-mirrors": [
    "https://<selected-reachable-mirror>"
  ]
}
```

*(TLS rule: keep HTTPS certificate verification **enabled**. Do **not** add `insecure-registries` unless the user explicitly verifies why and approves a one-time Informed Override.)*

### `npm` Mirrors
- **Liara:** `https://package-mirror.liara.ir/repository/npm/`
- **Runflare:** `https://mirror-npm.runflare.com` *(check per-IP free quota / paid plan)*

Scoped one-command or project `.npmrc` use (preferred over global changes):
```bash
npm install --registry=https://<selected-reachable-mirror>
```

*(TLS rule: keep `strict-ssl` set to `true` — omit any `strict-ssl false` snippet unless approving a one-time Informed Override.)*

### PyPI (`pip`) Mirrors
- **Liara:** `https://package-mirror.liara.ir/repository/pypi/simple`
- **Runflare:** `https://mirror-pypi.runflare.com/simple` *(check per-IP free quota / paid plan)*

Scoped single-install or env-var use (preferred over global changes):
```bash
pip install -i https://<selected-reachable-mirror> <package>
```
Or per-session:
```bash
export PIP_INDEX_URL="https://<selected-reachable-mirror>"
```

*(TLS rule: keep HTTPS certificate verification **enabled** — do **not** add `--trusted-host` unless approving a one-time Informed Override.)*

## 6. Option 5 — Your Own Option *(Bring Your Own)*

Support any custom solution supplied by the user — corporate HTTP proxy, private `Nexus` / `Artifactory` / `Harbor` registry, custom WireGuard/VPN tunnel, or another verified HTTPS mirror URL. Apply the same rules: test HTTPS reachability live, keep credentials strictly in git-ignored `docs/secrets/`, record non-secret mode in `docs/living/profile.md`, and keep TLS verification enabled by default.

## 7. Pre-Mutation Confirmation & Rollback

Before editing system DNS, `/etc/docker/daemon.json`, global `pip`/`npm` configs, or installing a proxy client:
1. Show the exact file/command to change and how to revert it.
2. Wait for explicit **`"yes"`**.
3. Re-test reachability and report honestly what passed or failed.
