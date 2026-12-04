# Security & Hardened Image Architecture

Modern hardened Kubernetes environments prioritize workload security and least privilege by enforcing strict runtime constraints. `oci-postgres` is architected to produce a rootless, hardened PostgreSQL container image (`postgres:19.0-alpine` base) and Helm chart that run out of the box under restricted security standards without requiring root privileges.

---

## Rootless PostgreSQL Dockerfile Architecture

Standard PostgreSQL container images set `PGDATA` to `/var/lib/postgresql/data` (or `/var/lib/postgresql/<major>/docker`), owned by UID `999` (`postgres`). When running in hardened Kubernetes clusters or rootless container runtimes:

- Containers are assigned a non-root UID (either `USER 1031` or an arbitrary dynamic non-root UID).
- Arbitrary UIDs execute with group 0 (`root` group) membership.
- Capabilities such as `CHOWN`, `SETUID`, and `SETGID` are dropped, so the entrypoint cannot `chown` directories or `gosu` from root.

[`Dockerfile`](../Dockerfile) and [`docker-entrypoint.sh`](../docker-entrypoint.sh) address these constraints directly:

- **Base Image**: Built on `docker.io/library/postgres:19.0-alpine` with `LANG=C.UTF-8`.
- **Why `/tmp/data`?**: Sets `ENV PGDATA=/tmp/data` and mounts persistent storage at `/tmp`, allowing any arbitrary UID in GID 0 to initialize and manage the PostgreSQL data directory without requiring ownership of `/var/lib/postgresql`.
- **Group 0 Permissions**: Recreates `/var/run/postgresql` and applies `chgrp -R 0` and `chmod -R g+rwX` across `/tmp` and `/var/run/postgresql`.
- **Arbitrary UID Entrypoint Support**: Ships a patched [`docker-entrypoint.sh`](../docker-entrypoint.sh) that skips root-only `chmod 03775 /var/run/postgresql` and uses `nss_wrapper` (with temporary files created via `mktemp` inside `/tmp`) whenever `id -u` is not present in `/etc/passwd`.
- **Non-Root Default User**: Runs as numeric `USER 1031` (compliant with Hadolint `DL3066` and `runAsNonRoot: true`).
- **Rootless Build Compatibility**: Builds cleanly in unprivileged user namespaces (rootless Podman/Buildah, Tekton, Kaniko) without host root privileges or `/var/run/docker.sock`.

---

## Hardened Container Standards (Kubernetes PSS `restricted`)

Under the Kubernetes **Pod Security Admission (PSA)** `restricted` profile and hardened container runtimes:

- **Must Run As Non-Root**: `podSecurityContext.runAsNonRoot: true` with numeric `USER 1031` (or arbitrary dynamic UID).
- **Arbitrary Dynamic UIDs**: Runtime paths (`/tmp`, `/var/run/postgresql`) use GID 0 (`g+rwX`) permissions so any non-root UID can initialize and run PostgreSQL.
- **Read-Only Root Filesystem**: `securityContext.readOnlyRootFilesystem: true` prevents writes to the container rootfs; `/tmp` is backed by the PVC (`postgres-pvc`) and `/var/run/postgresql` is backed by an `emptyDir` volume (`postgres-run`).
- **Drop All Capabilities**: `securityContext.capabilities.drop: ["ALL"]`.
- **Disallow Privilege Escalation**: `securityContext.allowPrivilegeEscalation: false`.
- **RuntimeDefault Seccomp**: `podSecurityContext.seccompProfile: { type: RuntimeDefault }`.
- **Credential Protection**: `automountServiceAccountToken: false` in the pod spec.
- **Unprivileged Ports**: Listens on port `5432` (> 1024).

### Compliance Matrix

| Security Dimension | Restricted Standard Requirement | Implementation in This Repo |
|---|---|---|
| **Build Execution** | Unprivileged / rootless builder compatible | Builds unprivileged via rootless Podman/Buildah (`mise run build`) |
| **User ID** | Non-root UID (`runAsNonRoot: true`) / dynamic UID | `USER 1031` in Dockerfile + `runAsNonRoot: true` in Helm (`deploy/helm/`) |
| **Group Permissions** | GID 0 (`root` group) with `g+rwX` | `chgrp -R 0` & `chmod -R g+rwX` on `/tmp` and `/var/run/postgresql` |
| **Root Filesystem** | Immutable rootfs (`readOnlyRootFilesystem: true`) | Enabled in Helm `securityContext` with PVC on `/tmp` + `emptyDir` on `/var/run/postgresql` |
| **Capabilities** | Must drop `ALL` capabilities | `capabilities.drop: ["ALL"]` in Helm chart |
| **Privilege Escalation** | Prohibited (`allowPrivilegeEscalation: false`) | Configured in Helm `securityContext` |
| **Seccomp Profile** | `RuntimeDefault` or `Localhost` | `seccompProfile: { type: RuntimeDefault }` |
| **Service Account Token** | Disabled unless required | `automountServiceAccountToken: false` in pod spec |
| **Port Binding** | Unprivileged (> 1024) | Listens on port `5432` |
| **Storage Layer** | Kubernetes CSI StorageClass | Standard PVC template with configurable `app.storageClass` and `fsGroup: 1031` |

---

## Local Environment & Hardened Podman Setup

To ensure container images and Helm charts tested locally behave identically in hardened Kubernetes clusters, this repository is designed to be used alongside the Podman configuration in [joeckr/dotfiles](https://github.com/joeckr/dotfiles).

The dotfiles repository provides a centralized [`containers.conf`](https://github.com/joeckr/dotfiles/blob/main/containers/containers.conf) (deployed to `~/.config/containers/containers.conf`) that enforces rootless and hardened container runtime restrictions locally:

| Security Rule | Podman Configuration | Description |
|---|---|---|
| **Random UID (`MustRunAsRange`)** | `userns = "auto"` | Allocates dynamic subordinate UID/GID ranges from `/etc/subuid` and `/etc/subgid`. Containers run unprivileged without mapping host root. |
| **Drop Capabilities** | `default_capabilities = ["NET_BIND_SERVICE"]` | Drops standard root capabilities (`CHOWN`, `DAC_OVERRIDE`, `FOWNER`, `SETUID`, `SETGID`, `SYS_CHROOT`, etc.) and permits only `NET_BIND_SERVICE`. |
| **Disallow Privileged** | `privileged = false` | Disallows privileged container execution by default. |
| **Seccomp Profile** | `seccomp_profile = "/usr/share/containers/seccomp.json"` | Enforces the runtime default seccomp profile (`RuntimeDefault`). |
| **Namespace Isolation** | `cgroupns`, `ipcns`, `pidns`, `utsns = "private"` | Enforces private container namespaces (host namespaces are forbidden in restricted profiles). |

### macOS Podman Machine Integration

On macOS, the dotfiles installer script (`brew/podman.sh`) automates the machine lifecycle:

1. Deploys `containers/containers.conf` to `~/.config/containers/containers.conf` on the host.
2. Initializing `podman machine init` automatically mounts `~/.config/containers` into `/etc/containers` inside the Fedora CoreOS VM.
3. Automatically symlinks `/etc/containers/containers.conf` to the VM user's config (`~core/.config/containers/containers.conf`) and restarts the Podman API service so all container executions immediately enforce these constraints.
