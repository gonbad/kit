# `google-colab-cli` Operations & Hygiene Guide

Flags evolve across releases — always inspect **`colab version`** and **`colab --help`** at runtime before relying on subcommand flags.

## 1. Platform Support & Installation

- **Linux & macOS:** Supported natively via CLI.
- **Windows:** Offer a manual browser/notebook handoff (exact `.ipynb` steps, return folder, resume cue) or Colab MCP Server workflow.
- **Install:** Check `which colab`. If missing:
  - Preferred: `uv tool install google-colab-cli`
  - Fallback: `pip install google-colab-cli`

## 2. Authentication & Session Checks

- **Preferred:** `--auth oauth2` (keep client OAuth JSON and cached tokens outside Git or in git-ignored `docs/secrets/`).
- **Alternative:** `--auth adc` (Application Default Credentials).
- **Verify:** Run `colab usage` (check quota/tier) and `colab sessions` (check active runtimes). Reference `colab logout` and `colab pay` when managing accounts or tiers.
- **Ubuntu desktop Keyring note:** Screen auto-lock can lock the desktop Keyring mid-job and interrupt credential refreshes — keep the session unlocked or adjust lock settings during long unattended runs.

## 3. Proven Runtime Hygiene & Pitfall Workarounds

- **Always tear down VMs:** Wrap automated jobs in `try/finally` calling **`colab stop`**, or prefer ephemeral **`colab run`** so runtimes terminate cleanly on errors or interrupts.
- **Avoid interactive TTY commands in automation:** Do not invoke `colab drivemount`, unpiped `colab repl`, or bare `colab ssh` inside non-interactive runner scripts.
- **No `from __future__ import annotations` with `colab exec -f ... --env`:** The `--env` preamble injects `os.environ` setup lines ahead of line 1, causing Python to throw `SyntaxError` on `from __future__ import annotations`.
- **Headless environment defaults:** Export `MPLBACKEND=Agg` (non-interactive plotting) and `PYTHONUNBUFFERED=1` (live streamed logs).
- **Large transfers (`> 1–4 MiB`, especially behind proxies):** Use chunked parallel upload/download with bounded timeouts, retry/resume, and **`SHA-256`** integrity verification on both sides.
- **Pre-upload sanitization:** Confirm uploaded bundles contain only intended inputs/scripts — never `docs/secrets/`, `.env*`, or personal credentials.
- **Output placement:** Save downloaded models, checkpoints, audio, or datasets outside `docs/` (for example, `layers/<NN-name>/` or `models/`).
