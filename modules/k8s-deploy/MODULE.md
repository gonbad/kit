---
id: k8s-deploy
name: "Kubernetes Deploy (استقرار کوبرنتیز)"
category: deploy
default: false
summary: "Existing-cluster Kubernetes deployment via kubectl (git-ignored packs/, kubit Pack examples, Kustomize/Helm, newer-chart check, ordered migration gate, dry-run diff, rollback)."
requires: []
conflicts: []
steps: ["k8s-packs", "k8s-deploy"]
---

# Kubernetes Deploy (`استقرار کوبرنتیز`)

Structured manifest/pack assembly, newer-chart check, dry-run diffing, atomic migration-before-rollout, CronJob hardening, rollout verification, and independent per-unit rollback for deploying workloads onto an **existing Kubernetes cluster** via `kubectl`.

## 1. When to Suggest / When NOT to Suggest

- **Suggest:** Deploying containers/services onto an existing Kubernetes cluster (`kubectl`), including **`kubit` `Pack` (`k8s.kubit.ir/v1alpha1`)** clusters or plain YAML / `Kustomize` / `Helm`.
- **Do NOT suggest:** Single-VPS Docker deployments (`server-infra`) or local non-cluster apps.

## 2. `/step 03-roadmap` Questions & Settings *(asked only after accepted)*

- **Cluster context & namespace:** exact target names *(verify live via `kubectl config get-contexts` — never guess production names)*.
- **Manifest / Pack style:** git-ignored **`packs/` with `kubit` `Pack` (`genpack`, `postgresql-ha`, `rabbitmq`, optional `redis-ha`)** *(one Pack per deployable unit for independent rollback)* · `Kustomize` · `Helm` · plain YAML.
- **Container registry & image tag strategy:** immutable SHA/SemVer tags *(recommended)* vs. floating tags.
- **Ingress / TLS controller & Secrets strategy:** cluster secret manager, `ExternalSecrets`, or git-ignored local `packs/` overrides (never committed to Git).
- **Proxy bypass:** Note whether local `HTTP_PROXY`/`HTTPS_PROXY` blocks cluster access (requiring `NO_PROXY="*" kubectl ...`).

## 3. Contributed Steps (`docs/steps/<NN>-<slug>.md`)

- **`k8s-packs` (or `k8s-manifests`):**
  1. Confirm root `.gitignore` ignores `packs/` and run `git check-ignore -v packs/<app>-backend.yaml` (`exit 0`) **before** writing any pack file.
  2. Check live `ClusterPackRepository` (when cluster access exists) for **newer chart versions** before pinning baselines.
  3. Assemble one separate Pack/manifest per deployable unit (backend API+worker+migration+cronjobs, each frontend/admin SPA, PostgreSQL, RabbitMQ, optional Redis) with resource requests/limits, readiness/liveness probes, safe CronJob flags, and `<PLACEHOLDER>` secret keys.
  4. Write a **secret-free** summary checklist inside `docs/versions/` (pack names, chart versions, hosts, rollback units — zero secret values).
- **`k8s-deploy`:** Confirm context + namespace, run `--dry-run=client` and `kubectl diff` (with `NO_PROXY="*"` if needed), obtain explicit **`"yes"`** before apply, enforce **ordered migration-before-rollout** (never split backend rollout and DB migration into separate deploys), verify rollout status/logs/health endpoints, and record one-command rollback per unit.

## 4. Living Docs & Project Paths Created

- Root **`packs/`** *(git-ignored!)* — locally assembled, environment-specific `kubit` `Pack` or manifest YAMLs.
- Non-secret cluster topology, namespace, ingress hosts, chart versions, and rollout/rollback docs in `docs/living/`.
- `kubeconfig*`, `packs/`, and plaintext secret values stay strictly outside Git (covered by root `.gitignore`).

## 5. Companion Guides *(read only once activated)*

- [kubectl-deploy.md](kubectl-deploy.md) — `git check-ignore` gate, newer-chart check, **sanitized `kubit` `Pack` workload examples**, safe apply sequence, atomic migration-before-rollout, CronJob hardening, same-host Ingress warning, and rollback.

## 6. Composition Hooks, Risks & Workarounds

- Works standalone or alongside `web-app` (and alongside `server-infra` if edge proxies/DNS are self-managed).
- *Wrong-cluster / shared-namespace risk:* Applying manifests to the wrong `kubectl` context can disrupt live workloads; *recommended workaround:* pass `--context` and `--namespace` explicitly on every command, inspect `kubectl diff`, and confirm `"yes"` before mutating.
- *Split-migration outage risk:* Launching new backend pods before database migrations finish causes 500s/boot crashes; *recommended workaround:* keep backend image + migration Job as one ordered deploy unit (wait for Job completion before rollout).
- *Same-host Ingress collision risk:* Adding a second Ingress resource for an already-routed host can break an entire SPA via ingress-nginx merging; *recommended workaround:* merge paths in one Ingress resource or route admin APIs on a separate subdomain.
