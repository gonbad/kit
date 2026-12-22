# `kubectl` Deployment, Verification & Rollback Guide

## 1. Hygiene & Secret Safety
- Keep `kubeconfig*` strictly outside Git or inside git-ignored `docs/secrets/` (`chmod 600`).
- Never commit plaintext Kubernetes `Secret` YAML values (`data:`/`stringData:`); commit templates/placeholders only and inject real secrets at runtime via secure secret tooling or untracked local overrides.
- Confirm `kubectl version --client` and active context before running commands.

## 2. Manifest Quality Checklist
- Pin immutable image tags (SemVer or digest, never bare `:latest` for production).
- Set realistic CPU/memory **requests and limits**.
- Configure **readiness** and **liveness** (plus startup when needed) probes.
- Set `securityContext` (non-root user, drop unnecessary capabilities) when compatible.
- Separate `ConfigMap` (non-secret) from `Secret` (credentials) and set explicit `namespace`.
- For multi-environment setups, use `Kustomize` (`base/` + `overlays/`) or `Helm` values cleanly.

## 3. Safe Apply Workflow
1. Inspect active target:
   - `kubectl config current-context`
   - Pass `--context <ctx> --namespace <ns>` explicitly on commands.
2. Validate locally:
   - `kubectl apply --dry-run=client -k <overlay>` (or `-f <dir>`)
   - `kubectl diff --context <ctx> --namespace <ns> -k <overlay>`
3. Summarize the diff (changed images, ports, replicas, ingress, deletions) and wait for explicit **`"yes"`** confirmation before mutating the cluster (unless pre-authorized in `docs/living/method/conventions.md`).
4. Apply & verify:
   - `kubectl apply --context <ctx> --namespace <ns> -k <overlay>`
   - `kubectl rollout status deployment/<name> --context <ctx> --namespace <ns>`
   - Check pods/events/logs (`get pods`, `describe`, `logs`) and hit live health endpoint.

## 4. Rollback Plan
- Roll back Deployment quickly: `kubectl rollout undo deployment/<name> --context <ctx> --namespace <ns>`.
- Record the previous good image tag/revision before every rollout so rollback stays one command away.
