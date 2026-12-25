# `kubectl` & `kubit` `Pack` Assembly, Deployment, Verification & Rollback Guide

## 1. Hygiene, `packs/` Git-Ignore Gate & Secret Safety

1. Keep **`packs/`** and **`kubeconfig*`** strictly out of Git (covered by root `.gitignore`).
2. **Verify BEFORE writing any pack file:**
   ```bash
   git check-ignore -v packs/<app>-backend.yaml
   ```
   Abort immediately if exit code is non-zero.
3. Never commit plaintext passwords, tokens, API keys, or Kubernetes `Secret` `data:`/`stringData:` values; never print secret values from `packs/` or live pods in chat or docs.
4. Confirm `kubectl version --client` and active context before running commands. If an environment proxy interferes with direct cluster access, prefix commands with **`NO_PROXY="*" kubectl ...`**.

## 2. Check for Newer Chart Versions First (`kubit` Clusters)

When deploying with `kubit` `Pack` (`apiVersion: k8s.kubit.ir/v1alpha1`, `kind: Pack`), verify live `ClusterPackRepository` versions before pinning baselines (report honestly if cluster metadata is unreachable):

```bash
NO_PROXY="*" kubectl get clusterpackrepositories
```

Common chart baselines (prefer newer verified versions when available in your cluster):
- `genpack` (`kubit-packs`) — baseline `~=0.1.112`
- `postgresql-ha` (`kubit-packs`) — baseline `~=0.8.1`
- `rabbitmq` (`kubit-paas`) — baseline `~=0.5.3`
- `redis-ha` (`kubit-packs`, only when required) — baseline `~=4.33.8`

## 3. Sanitized `kubit` `Pack` Workload Examples (`packs/`)

Use **one Pack per deployable unit** so each unit rolls back independently. Replace **every** `<PLACEHOLDER>` with real values strictly inside git-ignored `packs/` — **change all secrets before applying**.

### 3.1 `packs/<app>-postgresql-ha.yaml` *(Data Tier — Apply First)*

```yaml
apiVersion: k8s.kubit.ir/v1alpha1
kind: Pack
metadata:
  name: <app>-postgresql-ha
  namespace: <namespace>
spec:
  chart:
    repository:
      kind: ClusterPackRepository
      name: kubit-packs
    name: postgresql-ha
    version: "~=0.8.1"
  values:
    image:
      tag: "16"
    persistence:
      size: 10Gi
      storageClass: <storage-class>
    keeper:
      replicaCount: 1
      resources:
        requests: { cpu: 100m, memory: 256Mi }
        limits: { cpu: 500m, memory: 1Gi }
    proxy:
      replicaCount: 1
    sentinel:
      replicaCount: 1
    pgParameters:
      shared_buffers: 128MB
      min_wal_size: 80MB
      wal_buffers: 4MB
      shared_preload_libraries: pg_stat_statements
      pg_stat_statements.track: all
    superuserUsername: postgres
    superuserPassword: "<CHANGE_ME_SUPERUSER_PASSWORD>"
    replicationPassword: "<CHANGE_ME_REPLICATION_PASSWORD>"
    databases:
      - name: <app_db>
    adminer:
      enabled: false
```

### 3.2 `packs/<app>-rabbitmq.yaml` *(Message Broker — Optional)*

```yaml
apiVersion: k8s.kubit.ir/v1alpha1
kind: Pack
metadata:
  name: <app>-rabbitmq
  namespace: <namespace>
spec:
  chart:
    repository:
      kind: ClusterPackRepository
      name: kubit-paas
    name: rabbitmq
    version: "~=0.5.3"
  values:
    tag: "4.2"
    persistence:
      size: 5Gi
      storageClass: <storage-class>
    resources:
      requests: { cpu: 100m, memory: 256Mi }
      limits: { cpu: 500m, memory: 512Mi }
    rabbitmqPassword: "<CHANGE_ME_RABBITMQ_PASSWORD>"
```

### 3.3 `packs/<app>-redis-ha.yaml` *(Cache — Optional, Only When Required)*

```yaml
apiVersion: k8s.kubit.ir/v1alpha1
kind: Pack
metadata:
  name: <app>-redis-ha
  namespace: <namespace>
spec:
  chart:
    repository:
      kind: ClusterPackRepository
      name: kubit-packs
    name: redis-ha
    version: "~=4.33.8"
  values:
    replicas: 1
    image:
      tag: "7.2-alpine"
    auth: true
    redisPassword: "<CHANGE_ME_REDIS_PASSWORD>"
    persistentVolume:
      enabled: false
    redis:
      resources:
        requests: { cpu: 50m, memory: 128Mi }
        limits: { cpu: 250m, memory: 256Mi }
    haproxy:
      resources:
        requests: { cpu: 50m, memory: 64Mi }
        limits: { cpu: 250m, memory: 128Mi }
    sentinel:
      auth: true
      password: "<CHANGE_ME_SENTINEL_PASSWORD>"
      resources:
        requests: { cpu: 50m, memory: 64Mi }
        limits: { cpu: 200m, memory: 128Mi }
```

### 3.4 `packs/<app>-backend.yaml` *(`genpack`: API + Worker + Migration Job + CronJob + TLS Ingress)*

Replace `<org>` with the actual values root key expected by your cluster's `genpack` chart schema.

```yaml
apiVersion: k8s.kubit.ir/v1alpha1
kind: Pack
metadata:
  name: <app>-backend
  namespace: <namespace>
spec:
  chart:
    repository:
      kind: ClusterPackRepository
      name: kubit-packs
    name: genpack
    version: "~=0.1.112"
  vars:
    image: "<registry>/<app>-backend:<semver-or-sha-tag>"
  values:
    global:
      commonImagePullSecrets:
        - name: <registry-pull-secret>
      sharedConfigs:
        APP_ENV: production
        CORS_ALLOW_ORIGINS: "https://<app-host>,https://<admin-host>"
      sharedSecrets:
        DATABASE_URL: "<CHANGE_ME_DATABASE_URL>"
        JWT_SECRET: "<CHANGE_ME_JWT_SECRET>"
        RABBITMQ_URL: "<CHANGE_ME_RABBITMQ_URL>" # omit if RabbitMQ is not enabled
    <org>:
      workloads:
        api:
          kind: deployment
          replicaCount: 2
          pdb:
            minAvailable: 1
          podLabels:
            app.kubernetes.io/component: api
          containers:
            - name: api
              image: "{{ .Vars.image }}"
              command: ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
              ports:
                - containerPort: 8000
              resources:
                requests: { cpu: 100m, memory: 256Mi }
                limits: { cpu: 500m, memory: 512Mi }
              readinessProbe:
                httpGet: { path: /health/ready, port: 8000 }
                initialDelaySeconds: 10
                periodSeconds: 10
              livenessProbe:
                httpGet: { path: /health/live, port: 8000 }
                initialDelaySeconds: 20
                periodSeconds: 15
        worker:
          kind: deployment
          replicaCount: 1
          podLabels:
            app.kubernetes.io/component: worker
          containers:
            - name: worker
              image: "{{ .Vars.image }}"
              command: ["python", "-m", "app.worker"]
              resources:
                requests: { cpu: 50m, memory: 128Mi }
                limits: { cpu: 300m, memory: 256Mi }
        migration:
          kind: job
          enabled: true
          appendReleaseRevision: true
          containers:
            - name: migrate
              image: "{{ .Vars.image }}"
              command: ["alembic", "upgrade", "head"]
        hourly-tick:
          kind: cronjob
          enabled: true
          schedule: "0 * * * *"
          concurrencyPolicy: Forbid
          startingDeadlineSeconds: 120
          restartPolicy: Never
          successfulJobsHistoryLimit: 2
          failedJobsHistoryLimit: 2
          containers:
            - name: tick
              image: "{{ .Vars.image }}"
              command: ["python", "-m", "app.cli", "run-tick"]
      ingresses:
        api:
          host: "<api-host>"
          workloadName: api
          servicePort: 8000
          tls: true
```

> **Non-idempotent CronJob hardening:** Always set `concurrencyPolicy: Forbid`, `startingDeadlineSeconds`, and `restartPolicy: Never`. If your `genpack` chart schema rejects `backoffLimit` directly inside Pack values, patch the generated CronJob after reconciliation:
> `NO_PROXY="*" kubectl patch cronjob <name> --context <ctx> --namespace <ns> -p '{"spec":{"jobTemplate":{"spec":{"backoffLimit":0}}}}'`

### 3.5 `packs/<app>-frontend.yaml` *(`genpack`: Separate SPA Rollback Unit)*

```yaml
apiVersion: k8s.kubit.ir/v1alpha1
kind: Pack
metadata:
  name: <app>-frontend
  namespace: <namespace>
spec:
  chart:
    repository:
      kind: ClusterPackRepository
      name: kubit-packs
    name: genpack
    version: "~=0.1.112"
  vars:
    image: "<registry>/<app>-frontend:<semver-or-sha-tag>"
  values:
    global:
      commonImagePullSecrets:
        - name: <registry-pull-secret>
    <org>:
      workloads:
        web:
          kind: deployment
          replicaCount: 2
          pdb:
            minAvailable: 1
          podLabels:
            app.kubernetes.io/component: web
          containers:
            - name: web
              image: "{{ .Vars.image }}"
              ports:
                - containerPort: 80
              resources:
                requests: { cpu: 50m, memory: 64Mi }
                limits: { cpu: 200m, memory: 128Mi }
              readinessProbe:
                httpGet: { path: /, port: 80 }
                initialDelaySeconds: 5
                periodSeconds: 10
      ingresses:
        web:
          host: "<app-host>"
          workloadName: web
          servicePort: 80
          tls: true
```

*(Note: create a separate `packs/<app>-admin.yaml` Pack with its own `<admin-host>` for independent admin rollback.)*

## 4. Manifest Quality Checklist (Plain YAML / `Kustomize` / `Helm` / `Pack`)

- Pin immutable image tags (SemVer or digest — never bare `:latest` in production).
- Set realistic CPU/memory **requests and limits**, plus **readiness** and **liveness** probes.
- Set `securityContext` (non-root user, drop unnecessary capabilities) when compatible.
- Separate `ConfigMap` (`sharedConfigs`, non-secret) from `Secret` (`sharedSecrets`, credentials).
- **Same-host Ingress warning:** Never create a second `Ingress` object for a host that already has one — `ingress-nginx` merges same-host rules and annotations across separate objects, which can take down an entire SPA. Put all paths for one host inside a single `Ingress` resource (or route `/admin` on a separate API subdomain).
- For `Kustomize`, use `base/` + `overlays/` cleanly when not using `kubit` `Pack`.

## 5. Safe Apply Workflow & Ordered Migration Gate

1. Inspect active target:
   - `NO_PROXY="*" kubectl config current-context`
   - Pass `--context <ctx> --namespace <ns>` explicitly on every command.
2. Validate locally before mutating:
   - `NO_PROXY="*" kubectl apply --dry-run=client --context <ctx> --namespace <ns> -f packs/<unit>.yaml` (or `-k <overlay>`)
   - `NO_PROXY="*" kubectl diff --context <ctx> --namespace <ns> -f packs/<unit>.yaml`
3. Summarize the **secret-free** diff (chart versions, image tags, ports, replicas, ingress hosts, storage sizes, deletions) and wait for explicit **`"yes"`** confirmation before mutating the cluster (unless pre-authorized in `docs/living/method/conventions.md`).
4. **Apply in dependency order — keeping backend migration and rollout as ONE ordered unit:**
   - **Step A (data tier):** `postgresql-ha`, `rabbitmq`, optional `redis-ha` → confirm Ready.
   - **Step B (backend + migration as one maneuver):** Take a DB backup and check migration plan first. Verify that the Pack `migration` Job uses the **exact same backend image, env, secrets, and settings** and **completes before** new backend `Deployment`/`CronJob` pods serve traffic. If ordering is not enforced by the Pack operator, run an explicit one-off migration Job with matching env/secrets, `kubectl wait --for=condition=complete`, inspect logs, and then immediately apply the backend Pack (with `migration.enabled: false`). Never stop halfway or ship "backend now, migrate later."
   - **Step C (frontends/admin):** Apply frontend/admin Packs **only after** backend migration and health checks pass.
5. Verify rollout & live health:
   - `NO_PROXY="*" kubectl get packs,pods,jobs,ingress --context <ctx> --namespace <ns>`
   - `NO_PROXY="*" kubectl rollout status deployment/<name> --context <ctx> --namespace <ns>`
   - Hit live `/health/ready` endpoints (never dump env vars or secret values in chat/docs).

## 6. Rollback Plan

- Record the previous known-good image tag and chart version before every apply.
- For `Pack` rollbacks, revert the image tag inside the affected `packs/<unit>.yaml` and re-apply that unit (reverting backend + migration discipline together when schema changed; reverting frontend-only Packs independently).
- For plain `Deployment` rollbacks: `NO_PROXY="*" kubectl rollout undo deployment/<name> --context <ctx> --namespace <ns>`.
