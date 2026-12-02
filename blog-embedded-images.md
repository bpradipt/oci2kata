# Embedding Container Images into VM Image to speed up startup time for confidential containers

This guide shows how to embed a container image inside a confidential virtual
machine (VM) image to speed up start-up times of Confidential pod.

## The problem and solution

A confidential VM uses a CDH (Confidential Data Hub) to pull
the container image into the VM. Every pod start downloads the image from a
registry. A large container image like those having AI models significantly increases
the startup times.

### Solution

Embed the container images into the VM image.
At boot, a small service makes the layers visible to CDH.
When the Kata guest agent asks CDH for the image, CDH finds it locally and builds the
container with no network contact.

## Implementation

Depending on whether we use Kata/Qemu or Kata/remote-hypervisor, we have two
different mechanisms to embed the container images

| Kata | Where the image lives | What you rebuild per image change |
|---|---|---|
| Remote hypervisor (CAA) | inside the pod VM image | the pod VM image |
| Kata/QEMU (composable) | in a separate extension image | only the extension |

The two ways share the same image library change. They differ only in where the
cache is stored and how the VM loads it.


## Code Changes

We changed three projects.

### guest-components (the image library)

CDH uses `image-rs` to pull images. We added an opt-in fast path for embedded images.

- The store keeps a map named `reference_db`. It records each image reference
  and its ID.
- On every pull, `image-rs` checks the map first. If the reference is there,
  it skips the registry and builds the container from the layers on disk.
- After a normal pull, it records the reference, so the next pull is fast.

The fast path is opt-in. It is off by default, so existing deployments do not
change.

Key things to note:

- The map records both the tag form and the digest form. Container runtimes
  resolve a tag to a digest before they pass it on, so the cache works either
  way.
- The cached path runs signature verification again. A cached image whose
  signature does not match the trusted key is rejected. The check covers the
  manifest digest in `meta_store.json`. The layers on disk are not re-hashed,
  so the cache must sit on an integrity-protected medium such as a dm-verity
  rootfs or extension.
- Images with encrypted layers are never recorded. Serving them from the cache
  skips the key release that attestation gates.

The change is one commit on the `image-rs-embedded-cache-v0.23.1` branch:

```
feat(image-rs): add opt-in embedded image cache with signature verification
```

### cloud-api-adaptor (the remote-hypervisor path)

CAA builds the peer pod VM images with mkosi. We added a build target named
`make image-embedded` that builds a VM with the image baked in.

- The build compiles CDH and `cdh-oneshot` from the pinned guest-components
  fork, pulls the image with `cdh-oneshot`, and fails if the image did not
  land in `reference_db`.
- A boot-time service named `kata-image-cache` bind-mounts each layer into the
  CDH layer store, read-only, and installs `meta_store.json` last.
- A new mkosi profile named `embedded` enables the service only for embedded
  images.
- The pod turns the cache on with `enable_embedded_image_cache = true` in its
  `cdh.toml`, so attestation covers the setting.

The key design choice is to bind-mount each layer onto a writable layer store,
instead of mounting the whole cache read-only. If the store is read-only, CDH
fails when it adds a layer for an image not in the cache. A writable store with
read-only bind mounts gives both results. Cached images start fast, and new
images still pull normally.

### kata-containers (the QEMU path)

For Kata/QEMU, we used the composable feature. The cache ships as a separate
extension, not in the root filesystem.

Kata 4.4 already mounts guest extensions read-only before the agent starts. We
added a base-image unit named `kata-image-cache-setup@.service`. It
bind-mounts each layer from an extension into the CDH store and installs the
metadata last. It refuses an extension that is not dm-verity verified, and it
accepts one cache extension per VM.

The extension is built the same way as the CAA cache. Pull with `cdh-oneshot`,
pack as EROFS, and protect with dm-verity.

## Testing

We tested both paths with the registry blocked, so the image can come only
from the embedded cache.

### The remote hypervisor (CAA BYOM)

We ran CAA with the BYOM provider on a kind cluster. In BYOM, the VM is a
Docker container, so you can inspect the CDH journal directly.

We baked `nginx` into the pod VM and blocked the registry inside the VM. The
pod reached Ready in 10 seconds. The CDH journal showed this line:

```
INFO image_rs::image: Image docker.io/library/nginx:latest found in local cache, creating bundle
```

That line is the proof. CDH pulled nothing. It found the image in the cache and
built the container.

As a control, we ran a pod with `redis`, which was not in the cache, with the
same block. It failed with a pull error. The cache serves the embedded image,
and a non-embedded image still needs the registry.

### Kata/QEMU (composable)

We built a busybox cache extension, attached it to the runtime configuration,
and blocked the VM egress to port 443. The pod still reached Running. The
command `uname -r` inside the container returned `6.18.62`, the kata 4.4.0
guest kernel. That proves the VM served the image from the cache.

## How fast is it?

We measured pod start time for a large image, `python:3.12`, 411 MB compressed
and 1.6 GB uncompressed.

| Case | Median start time |
|---|---|
| Regular pod (runc), image on the node | 1.82 s |
| kata-remote embedded, registry blocked | 6.82 s |
| kata-remote non-embedded, registry open | 61.72 s |


## How to bake the images

One step is common to both paths. Pull the image with `cdh-oneshot`, the
one-shot CDH command from the patched guest-components. It writes the layers
and `meta_store.json` that CDH reads at runtime.

```bash
# the patched CDH CLI (see "guest-components" above)
ONESHOT=/path/to/cdh-oneshot
IMAGE=docker.io/library/nginx:latest

# work_dir must match the CDH runtime image work dir, so the layer paths line up
mkdir -p /run/kata-containers/image

cat > /tmp/cdh-build.toml <<'EOF'
[kbc]
name = "offline_fs_kbc"
url = ""

[image]
work_dir = "/run/kata-containers/image"
enable_embedded_image_cache = true
EOF

$ONESHOT --config /tmp/cdh-build.toml pull-image \
    --image-url "$IMAGE" \
    --bundle-path /tmp/pull-bundle
```

That command produces two things.

- `/run/kata-containers/image/layers/0..N`, the extracted layer directories.
- `/run/kata-containers/image/meta_store.json`, with `reference_db` mapping
  both the tag and the digest form to the config digest.

What happens next depends on the path.

- For CAA, `make image-embedded EMBEDDED_IMAGE=...` runs the pull in the build
  and copies the layers and `meta_store.json` into the pod VM.
- For Kata/QEMU, pack the layers and `meta_store.json` into an EROFS extension
  with dm-verity. Use `build-image-cache-extension.sh` in this repository, or
  the in-tree `tools/osbuilder/image-builder/build_image_cache_extension.sh`.
- For signed images, also embed the signature key and policy with
  `build-signed-cache-extension.sh`.

## Benefits and limits

Following the benefits:
- Pods start fast. Image creation drops from a network download to a local
  mount.
- The VM works offline or air-gapped. Embedded images need no registry access.
- The pod is resilient. Rate limits and registry outages do not block it.
- The image stays inside the trusted VM boundary, on a dm-verity-protected
  medium.

Following are the limitations:

- Do not embed images that carry secrets. dm-verity stops tampering, but the
  layers are stored decrypted and readable by anyone with the file.
- Kata/QEMU accepts one cache extension per VM. Put several images in one
  extension instead.

For very large images, the cache grows the VM image. For fast local
registries, the trade-off does not pay off. Measure first.

## Where to find the changes

The changes live on branches of the `bpradipt` forks.

| Project | Branch | Commits | What |
|---|---|---|---|
| guest-components | `image-rs-embedded-cache-v0.23.1` | `6beedf9a` | opt-in `reference_db` fast path and signature verification |
| cloud-api-adaptor | `feature/embedded-image-cache-v0.24.0` | `a62e16e8`, `f505a9a2`, `65916955` | `image-embedded` build, cache boot service, build guide, GC pin |
| kata-containers | `embedded-image-cache-composable-4.4.0` | `36b3f75b1`, `52cb69251` | `kata-image-cache-setup` unit, generator wiring, extension builder |

The CAA build pins the guest-components fork at `GC_BRANCH =
image-rs-embedded-cache-v0.23.1`.

The branches are based on the release tags for the Confidential Containers
v0.24.0 release. guest-components uses `v0.23.1`, cloud-api-adaptor uses
`v0.24.0`, and kata-containers uses `4.4.0`.

The technical details, build scripts, and test records are in the project
repository.

- [embedded-images-v0.24.0-validation.md](embedded-images-v0.24.0-validation.md): the rebase and both validations
- [embedding-container-image-in-caa.md](embedding-container-image-in-caa.md): the CAA approach
- [composable-embedded-cache.md](composable-embedded-cache.md): the composable extension design
- [composable-embedded-cache-test.md](composable-embedded-cache-test.md): the composable test record
- [experiments-byom.md](experiments-byom.md): the BYOM test described here
- [perf_analysis.md](perf_analysis.md): the measurements in detail
