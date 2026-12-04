# Helm Chart & Subchart Usage

The Helm chart under [`deploy/helm/`](../deploy/helm/) deploys the rootless `ghcr.io/joeckr/postgres` container image with Kubernetes Pod Security Standards (`restricted`) defaults, including `readOnlyRootFilesystem: true`, persistent storage, optional schema initialization, and external secret wiring. It is published as an OCI Helm artifact to GitHub Container Registry at `oci://ghcr.io/joeckr/charts/postgres`.

---

## Consuming as a Subchart in `lab-*` Repositories

`lab-*` repositories consume this chart as a Helm dependency in their own `deploy/helm/Chart.yaml`:

```yaml
apiVersion: v2
name: lab-example
version: 0.1.0
dependencies:
  - name: postgres
    version: "1.x.x"
    repository: "oci://ghcr.io/joeckr/charts"
```

Build the chart dependencies:

```bash
helm dependency build deploy/helm/
```

Configure the `postgres` subchart in the parent chart's `values.yaml`:

```yaml
postgres:
  app:
    name: postgres
    db: appdb
    user: appuser
    storageSize: 5Gi
    storageClass: ""
  initSchema:
    enabled: false
  secret:
    create: false
    existingSecret: lab-example-db-secret
    keys:
      password: POSTGRES_PASSWORD  # betterleaks:allow
```

---

## Secret Management & `existingSecret` Wiring

By default (`secret.create: true` and `secret.existingSecret: ""`), the chart creates an `Opaque` Kubernetes `Secret` named `<app.name>-secret` populated from `secret.data` and injects a `checksum/secret` pod annotation so secret updates trigger a rollout.

For production or GitOps deployments (for example with **External Secrets Operator** or Sealed Secrets), disable chart-managed secret creation and point to an externally managed `Secret`:

```yaml
secret:
  create: false
  existingSecret: my-external-postgres-secret
  keys:
    password: POSTGRES_PASSWORD  # betterleaks:allow
```

The `Deployment` maps `POSTGRES_PASSWORD` via `secretKeyRef` using `secret.existingSecret` (when set) and the key name configured in `secret.keys.password`.

---

## Schema Initialization (`initSchema` / `schema.sql`)

PostgreSQL executes scripts found in `/docker-entrypoint-initdb.d/` on first startup when `$PGDATA` (`/tmp/data`) is empty:

- **Local Compose:** [`compose.yml`](../compose.yml) bind-mounts [`schema.sql`](../schema.sql) into `/docker-entrypoint-initdb.d/schema.sql:z`.
- **Helm Chart:** Disabled by default (`initSchema.enabled: false`). When enabled (`--set initSchema.enabled=true`), the chart creates a `ConfigMap` (`postgres-schema`) from [`deploy/helm/config/schema.sql`](../deploy/helm/config/schema.sql) and mounts it at `/docker-entrypoint-initdb.d/schema.sql` using `subPath: schema.sql`.

---

## Storage, Persistence & Read-Only Root Filesystem

The chart provisions a `PersistentVolumeClaim` (`postgres-pvc`) and mounts writable paths cleanly so the container runs with `readOnlyRootFilesystem: true`:

| Mount Path | Volume Type | Purpose |
|---|---|---|
| `/tmp` | `PersistentVolumeClaim` (`postgres-pvc`) | Hosts `PGDATA=/tmp/data`, temporary query files, and `nss_wrapper` temp files during `initdb`. |
| `/var/run/postgresql` | `emptyDir` (`postgres-run`) | Hosts the PostgreSQL Unix domain socket (`.s.PGSQL.5432`) and lock file. |
| `/docker-entrypoint-initdb.d/schema.sql` | `ConfigMap` (`postgres-schema`, optional) | Mounted read-only when `initSchema.enabled: true`. |

Configure `app.storageClass` if your cluster requires a specific CSI storage provisioner (e.g., `local-path`, `mayastor`, `ceph-block`), or leave it as `""` to use the cluster default `StorageClass`. `app.podSecurityContext.fsGroup: 1031` ensures mounted CSI volumes are writable by the non-root user.

---

## Standalone Installation

Install directly from this repository:

```bash
helm upgrade --install postgres ./deploy/helm \
  --set secret.data.POSTGRES_PASSWORD="your-secure-password"  # betterleaks:allow
```

Or install from GHCR OCI:

```bash
helm upgrade --install postgres oci://ghcr.io/joeckr/charts/postgres \
  --set secret.create=false \
  --set secret.existingSecret=my-postgres-secret
```

---

## Configuration Reference (`deploy/helm/values.yaml`)

| Parameter | Description | Default |
|---|---|---|
| `app.name` | Deployment, container, and Service name | `postgres` |
| `app.replicaCount` | Number of replicas | `1` |
| `app.resources` | Container resource requests and limits | `{ limits: { cpu: 100m, memory: 200Mi } }` |
| `app.image` | Container image repository | `ghcr.io/joeckr/postgres` |
| `app.tag` | Image tag override (defaults to `Chart.appVersion`) | `""` |
| `app.pullPolicy` | Image pull policy | `IfNotPresent` |
| `app.port` | PostgreSQL service and container port | `5432` |
| `app.db` | Default database name (`POSTGRES_DB`) | `postgres` |
| `app.user` | PostgreSQL superuser name (`POSTGRES_USER`) | `postgres` |
| `app.podAnnotations` | Extra annotations merged onto pod template | `{}` |
| `app.storageAccessMode` | PVC access mode | `ReadWriteOnce` |
| `app.storageSize` | PVC storage request | `1Gi` |
| `app.storageClass` | StorageClass name (`""` uses cluster default) | `""` |
| `app.podSecurityContext` | Pod security context (`runAsNonRoot`, `seccompProfile`, `fsGroup`) | `runAsNonRoot: true`, `RuntimeDefault`, `fsGroup: 1031` |
| `app.securityContext` | Container security context (`allowPrivilegeEscalation`, `readOnlyRootFilesystem`, `capabilities`) | `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true`, `drop: [ALL]` |
| `initSchema.enabled` | Enable ConfigMap-based `schema.sql` initialization | `false` |
| `secret.create` | Create a Kubernetes `Secret` when `existingSecret` is empty | `true` |
| `secret.existingSecret` | Existing Kubernetes `Secret` name to reference instead of creating one | `""` |
| `secret.keys.password` | Key inside the `Secret` holding `POSTGRES_PASSWORD` | `POSTGRES_PASSWORD` |
| `secret.data.POSTGRES_PASSWORD` | Password stored when `secret.create: true` | `changeme` |
