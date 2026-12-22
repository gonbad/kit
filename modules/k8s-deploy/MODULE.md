---
id: k8s-deploy
name: "Kubernetes Deploy (استقرار کوبرنتیز)"
category: deploy
default: false
summary: "Existing-cluster Kubernetes deployment via kubectl (context/namespace checks, manifests/Kustomize/Helm, dry-run diff, rollback)."
requires: []
conflicts: []
steps: ["k8s-manifests", "k8s-deploy"]
---

# Kubernetes Deploy (`استقرار کوبرنتیز`)

Structured manifest authoring, dry-run diffing, rollout verification, and rollback workflow for deploying workloads onto an **existing Kubernetes cluster** via `kubectl`.

## 1. When to Suggest / When NOT to Suggest

- **Suggest:** Deploying containers/services onto an existing Kubernetes cluster (`kubectl`).
- **Do NOT suggest:** Single-VPS Docker deployments (`server-infra`) or local non-cluster apps.

## 2. `/step 03-roadmap` Questions & Settings *(asked only after accepted)*

- **Cluster context & namespace:** exact target names *(verify live via `kubectl config get-contexts` — never guess production names)*.
- **Manifest style:** plain YAML · `Kustomize` *(default for multi-env)* · `Helm`.
- **Container registry & image tag strategy:** immutable SHA/SemVer tags *(recommended)* vs. floating tags.
- **Ingress / TLS controller & Secrets strategy:** cluster secret manager, `ExternalSecrets`, or sealed/local git-ignored Secret manifests.

## 3. Contributed Steps (`docs/steps/<NN>-<slug>.md`)

- **`k8s-manifests`:** Author Deployment/StatefulSet, Service, Ingress, ConfigMap, resource requests/limits, readiness/liveness probes, and Secret placeholders (zero plaintext secrets committed).
- **`k8s-deploy`:** Confirm context + namespace, run `--dry-run=client` and `kubectl diff`, obtain explicit `"yes"` before apply, verify rollout status/logs, record rollback command.

## 4. Living Docs & Project Paths Created

- Non-secret cluster topology, namespace, ingress host, and rollout docs in `docs/living/`.
- `kubeconfig*` and plaintext secret values stay strictly outside Git or in git-ignored `docs/secrets/` (covered by root `.gitignore`).

## 5. Companion Guides *(read only once activated)*

- [kubectl-deploy.md](kubectl-deploy.md) — Context safety, manifest checklist, dry-run/diff, rollout, and rollback commands.

## 6. Composition Hooks, Risks & Workarounds

- Works standalone or alongside `web-app` (and alongside `server-infra` if edge proxies/DNS are self-managed).
- *Wrong-cluster / shared-namespace risk:* Applying manifests to the wrong `kubectl` context can disrupt live workloads; *recommended workaround:* pass `--context` and `--namespace` explicitly on every command, inspect `kubectl diff`, and confirm `"yes"` before mutating.
