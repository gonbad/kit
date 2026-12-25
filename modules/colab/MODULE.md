---
id: colab
name: "Google Colab CLI (گوگل کولب)"
category: execution
default: false
summary: "google-colab-cli GPU/TPU offload (T4/paid tiers), OAuth2/ADC auth, chunked transfer, and guaranteed colab stop teardown."
requires: []
conflicts: []
steps: ["colab-setup", "colab-run"]
---

# Google Colab CLI (`گوگل کولب`)

Offloads GPU/TPU compute (embeddings, model training/fine-tuning, audio/video separation, ML inference) to Google Colab via `google-colab-cli` when local hardware lacks a suitable accelerator.

## 1. When to Suggest / When NOT to Suggest

- **Suggest:** Workloads needing CUDA/GPU/TPU where `docs/living/profile.md` shows CPU-only or insufficient local VRAM.
- **Do NOT suggest:** Light CPU scripts, pure text/doc tasks, or when a local GPU already handles the workload comfortably.

## 2. `/step 03-roadmap` Questions & Settings *(asked only after accepted)*

- **Compute tier:** `free T4` *(default)* vs. paid `L4` / `A100` / `H100` *(state cost/quota risk clearly before choosing paid tiers)* vs. **your own GPU host/cloud API** *(e.g., Kaggle, Vast.ai, RunPod, local server — credentials strictly in `docs/secrets/`)*.
- **Auth mode:** `oauth2` *(default)* vs. `adc` *(Application Default Credentials)*.
- **Proxy needed?** `no` *(default)* vs. `yes` *(see `network-access`; store proxy credentials in `docs/secrets/`)*.
- **Local output folder (outside `docs/`):** e.g., `layers/<layer>/` or `models/`.

## 3. Contributed Steps (`docs/steps/<NN>-<slug>.md`)

- **`colab-setup`:** Check OS support (Linux/macOS CLI vs. Windows manual handoff), install `google-colab-cli`, guide OAuth2/ADC login, verify `colab usage` and `colab sessions`.
- **`colab-run`:** Run pre-upload sanitization, execute job with `try/finally colab stop` (or ephemeral `colab run`), transfer outputs safely with `SHA-256`, verify results outside `docs/`.

## 4. Living Docs & Project Paths Created

- Credentials/OAuth client JSON/tokens stay outside Git or inside git-ignored `docs/secrets/`.
- Downloaded model/media/data outputs live outside `docs/` (e.g., `layers/<NN-name>/` or `models/`).

## 5. Companion Guides *(read only once activated)*

- [colab-cli-guide.md](colab-cli-guide.md) — Verified install, auth, headless execution pitfalls, chunked transfer, teardown hygiene.

## 6. Composition Hooks, Risks & Workarounds

- Acts as the `external-gpu` executor inside `layered-pipeline`.
- *Runaway quota / idle VM risk:* Forgotten Colab sessions drain compute units; *recommended workaround:* wrap automated runs in `try/finally` calling `colab stop` (or use ephemeral `colab run`).
- *Data privacy risk:* Uploading raw workspace files sends data to remote cloud VMs; *recommended workaround:* run a quick pre-upload sanitization check excluding `docs/secrets/` and unrelated personal files.
