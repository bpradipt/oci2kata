# Embedded Images on the v0.24.0 Release — Rebase & Validation

The embedded image cache work was rebased from the previous branches onto the
Confidential Containers **v0.24.0** release and re-validated end-to-end for both
delivery mechanisms (CAA BYOM and Kata/QEMU composable).

## Rebased branches

| Project | Branch | Base | Commits |
|---|---|---|---|
| guest-components | `image-rs-embedded-cache-v0.23.1` | `v0.23.1` | `6beedf9a` |
| cloud-api-adaptor | `feature/embedded-image-cache-v0.24.0` | `v0.24.0` | `a62e16e8`, `f505a9a2`, `65916955` |
| kata-containers | `embedded-image-cache-composable-4.4.0` | `4.4.0` | `36b3f75b1`, `52cb69251` |

The v0.24.0 component pins are: guest-components `v0.23.1`, cloud-api-adaptor
`v0.24.0`, kata-containers `4.4.0`. The CAA `GC_BRANCH` pin now points at
`image-rs-embedded-cache-v0.23.1` (commit `65916955`).

## Validation

### 1. CAA BYOM (kata-remote)

- Patched CDH (`v0.23.1-6beedf9a`) and `cdh-oneshot` built from
  `image-rs-embedded-cache-v0.23.1`.
- Embedded podvm built from `feature/embedded-image-cache-v0.24.0`, with the
  cache pre-pulled by `cdh-oneshot`.
- CAA v0.24.0 deployed on kind (BYOM provider); `kata-remote` RuntimeClass.

**Result:** pod `embedded-on` reached `1/1 Running`, and the CDH journal showed

```
INFO image_rs::image: Image docker.io/library/nginx:latest found in local cache, creating bundle
```

i.e. nginx was served from the embedded cache with no registry contact.

### 2. Kata/QEMU composable (runtime-rs)

- Base image (`kata-ubuntu-resolute.image`) repacked with the
  `kata-image-cache-setup@.service` unit, script and updated generator from
  `embedded-image-cache-composable-4.4.0`, then dm-verity recomputed.
- Coco extension rebuilt with the patched (musl) CDH.
- `imgcache` extension built with pre-pulled busybox layers + `meta_store.json`.
- Runtime-rs config wired with both extensions and `force_guest_pull`.

**Result:** pod `composable-cache` reached `1/1 Running` **with the guest's
egress to `:443` blocked**; `uname -r` inside the container returned `6.18.62`
(the kata 4.4.0 guest kernel), proving busybox was served from the embedded
cache.

## Infrastructure fixes required (not part of the rebase)

These were environment/upstream issues hit while re-validating, and are worth
reporting upstream:

- **BYOM base image stale:** `podvm-byom-e2e-image-amd64:latest` still shipped
  kata-agent 3.31.0 (June 2026). A fresh v0.24.0 image (kata-agent 4.4.0) was
  built with `make podvm-binaries image-container image-byom-e2e-container`.
- **`config-drive.service` udevadm missing** in the BYOM image (blocks
  `process-user-data` via `Requires=`), worked around with a no-op override.
- **kata-agent 4.4.0 `init-data` scan** propagates `ENOMEDIUM` on the host
  `/dev/sdb` leaked by `--privileged`, worked around by removing `/dev/sd*`
  before the agent starts.
- **4.4.0 base image is EROFS** (not ext4), so the base-image injection had to
  extract/repack rather than mount-and-edit.
- **runtime-rs needs `force_guest_pull`** for the CoCo guest-pull path.
