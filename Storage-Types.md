# Storage Types

## Why we switched from MinIO to SeaweedFS (March 2026)

Starting with releases from **March 2026**, the ReportPortal Kubernetes chart **default storage is SeaweedFS** instead of MinIO.

- **MinIO changed its license** to [GNU AGPL v3](https://blog.min.io/from-open-source-to-free-and-open-source-minio-is-now-fully-licensed-under-gnu-agplv3), which can affect distribution and compliance for some users.
- MinIO has moved toward a **maintenance-only** open-source offering and directs users to its commercial product **[AIStor](https://blog.min.io/aistor-overview)** for active development and enterprise features (see also [MinIO ends active development, steers users toward paid AIStor](https://linuxiac.com/minio-ends-active-development/)).

We chose **SeaweedFS** as the default: it is **Apache 2.0** licensed, S3-compatible, and suitable as a drop-in object store for ReportPortal. You can still use MinIO if you prefer.

---

## Storage backends overview

The chart supports **four storage backends**. Set `storage.type` and enable or disable the matching subchart. All options are defined in [reportportal/values.yaml](https://github.com/reportportal/kubernetes/blob/master/reportportal/values.yaml).

| Type          | Use case                                | Subchart to install | Default in chart |
|---------------|------------------------------------------|----------------------|------------------|
| **SeaweedFS** | S3-compatible, Apache 2.0                | `seaweedfs`          | ✅ Default       |
| **MinIO**     | S3-compatible, self-hosted (AGPL)        | `minio`              | —                |
| **S3**        | AWS S3 or any S3-compatible API          | none                 | —                |
| **FS**        | Shared filesystem (NFS, Filestore, …)    | none                 | —                |

Use **Helm `--set`** for quick overrides or a **values file** (`-f`) for full config. Chart path: `./reportportal` (from this repo) or `reportportal/reportportal` (if added as a Helm repo).

---

## 1. SeaweedFS (default, recommended)

Apache 2.0 licensed, S3-compatible object storage. One pod (all-in-one) with one PVC; S3 API on port 8333. Credentials come from `storage.accesskey` / `storage.secretkey` in values.

**Helm (no extra flags — defaults):**

```bash
helm upgrade --install my-release \
  --set uat.superadminInitPasswd.password="MyPassword" \
  reportportal
```

Or explicitly:

```bash
helm upgrade --install my-release \
  --set uat.superadminInitPasswd.password="MyPassword" \
  --set storage.type=seaweedfs \
  --set seaweedfs.install=true \
  --set minio.install=false \
  reportportal
```

**Optional values file** (e.g. `my-values.yaml`):

```yaml
storage:
  type: seaweedfs
  accesskey: rpuser
  secretkey: miniopassword
  ssl: false

seaweedfs:
  install: true
  allInOne:
    data:
      size: "20Gi"
  s3:
    enableAuth: true
    credentials:
      admin:
        accessKey: rpuser
        secretKey: miniopassword

minio:
  install: false
```

Install with: `helm upgrade --install my-release -f my-values.yaml reportportal`

---

## 2. MinIO — continue using MinIO

If you want to **keep using MinIO** (e.g. existing deployments or preference for MinIO/AIStor), set storage type to MinIO and install the MinIO subchart instead of SeaweedFS.

**Helm:**

```bash
helm upgrade --install my-release \
  --set uat.superadminInitPasswd.password="MyPassword" \
  --set storage.type=minio \
  --set seaweedfs.install=false \
  --set minio.install=true \
  reportportal
```

**Optional values file:**

```yaml
storage:
  type: minio
  accesskey: rpuser
  secretkey: miniopassword
  endpoint: ""
  ssl: false
  port: 9000
  bucket:
    type: multi
    bucketDefaultName: "rp-bucket"

seaweedfs:
  install: false

minio:
  install: true
  auth:
    rootUser: rpuser
    rootPassword: miniopassword
  persistence:
    size: 50Gi
```

For credentials from a Kubernetes secret, use `storage.secretName`, `storage.accesskeyName`, `storage.secretkeyName` and MinIO’s `auth.existingSecret` (see [values.yaml](https://github.com/reportportal/kubernetes/blob/master/reportportal/values.yaml)).

---

## 3. S3

Use AWS S3 or any S3-compatible endpoint (no built-in object store). Set `storage.type=s3`, disable both SeaweedFS and MinIO.

**Helm (e.g. AWS with IRSA):**

```bash
helm upgrade --install my-release \
  --set uat.superadminInitPasswd.password="MyPassword" \
  --set storage.type=s3 \
  --set storage.region=us-east-1 \
  --set seaweedfs.install=false \
  --set minio.install=false \
  reportportal
```

**With inline credentials:**

```bash
helm upgrade --install my-release \
  --set uat.superadminInitPasswd.password="MyPassword" \
  --set storage.type=s3 \
  --set storage.region=us-east-1 \
  --set storage.accesskey=AKIA... \
  --set storage.secretkey=... \
  --set seaweedfs.install=false \
  --set minio.install=false \
  reportportal
```

For EKS with IRSA, set `global.serviceAccount.annotations.eks\.amazonaws\.com/role-arn` (see [values.yaml](https://github.com/reportportal/kubernetes/blob/master/reportportal/values.yaml)).

---

## 4. FS (filesystem)

Use a shared filesystem (NFS, GKE Filestore, etc.). The chart creates a PVC and mounts it at `storage.volume.defaultPath` in API, UAT, Jobs, and Analyzer pods.

**Helm:**

```bash
helm upgrade --install my-release \
  --set uat.superadminInitPasswd.password="MyPassword" \
  --set storage.type=filesystem \
  --set storage.volume.capacity=10Gi \
  --set storage.volume.storageClassName=standard \
  --set seaweedfs.install=false \
  --set minio.install=false \
  reportportal
```

---

## Summary: key values per type

| Type       | `storage.type` | `seaweedfs.install` | `minio.install` | Extra (examples)                |
|------------|----------------|---------------------|------------------|----------------------------------|
| SeaweedFS  | `seaweedfs`    | `true`              | `false`          | —                                |
| MinIO      | `minio`        | `false`             | `true`           | `storage.port=9000`              |
| S3         | `s3`           | `false`             | `false`          | `storage.region`, credentials or IRSA |
| FS         | `filesystem`   | `false`             | `false`          | `storage.volume.capacity`, `storageClassName` |

All storage-related parameters (bucket, secretName, endpoint, ssl, volume, etc.) are documented in [reportportal/values.yaml](https://github.com/reportportal/kubernetes/blob/master/reportportal/values.yaml).

For more examples and values snippets, see [Storage Examples](https://github.com/reportportal/kubernetes/blob/master/docs/storage-examples.md) in the docs.
