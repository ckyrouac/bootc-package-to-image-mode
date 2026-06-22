# `bootc install from-existing-root`

**Status:** Experimental proof-of-concept (`--help` hidden; not production-ready)  
**Implementation:** `crates/lib/src/install/from_existing.rs` in the bootc repository  
**Date:** 2026-06-22

---

## Overview

`bootc install from-existing-root` is a new subcommand that converts a running
package-mode Linux system into a bootc-managed image-mode system in a single
command. It implements the "Type A / push-button" migration workflow described in
`TECHNICALL-FEASIBILITY.md`: take any live package-mode system, snapshot it
into an OCI image, and hand off to the existing `bootc install to-existing-root`
machinery to perform the actual bootloader and ostree setup.

The command is run **directly on the host** (not inside a container), requires
root, and is deliberately destructive: `/boot` is wiped and the bootloader
replaced. A countdown warning is printed unless `--acknowledge-destructive` is
passed.

---

## Design Philosophy: The "Black Box" Snapshot

The core strategy is a faithful snapshot of the running filesystem, not a clean
reproducible build. The goal is to capture **everything** — including non-RPM
content, DKMS out-of-tree kernel modules, software in `/opt`, and any other
manual changes — so that the converted system behaves identically to the
package-mode system after reboot.

This trades image cleanliness and long-term maintainability for immediate
correctness and simplicity of implementation. The resulting image is a migration
artifact: the intended follow-up is to eventually build a proper
`Containerfile`-based image derived from a standard bootc base image.

---

## Command-Line Interface

```
bootc install from-existing-root [OPTIONS] --image-ref <IMAGE_REF>
```

| Option | Description |
|---|---|
| `--image-ref <REF>` | Registry reference to push the snapshot to (e.g. `registry.example.com/myorg/myhost:latest`) |
| `--acknowledge-destructive` | Skip the countdown warning |
| `--reboot` | Reboot immediately after installation completes |
| `--cleanup` | Enable `bootc-destructive-cleanup.service` to remove old OS content from `/sysroot` on first boot |
| `--root-ssh-authorized-keys <PATH>` | Inject an `authorized_keys` file for root (forwarded to `to-existing-root`) |
| `--skip-push` | Skip pushing to a registry; install from local container storage (useful for air-gapped or local testing) |
| `--composefs-backend` | Use the composefs storage backend (forwarded to `to-existing-root`) |
| `--local-image-name <NAME>` | Name for the intermediate image in local buildah/podman storage (default: `bootc-snapshot:latest`) |

---

## How It Works: The Five Phases

The command orchestrates five sequential phases:

```
Phase 1: Validate prerequisites
    ↓
Phase 2: Gather system information
    ↓
Phase 3: Create OCI snapshot image (via buildah)
    ↓
Phase 4: Push to registry (via podman push)
    ↓
Phase 5: Install via `bootc install to-existing-root` (via podman run)
```

### Phase 1 — Validate Prerequisites

Before doing any destructive work, the command checks:

- Running as root with `CAP_SYS_ADMIN`
- Running on the **host**, not inside a container (`/run/container_type` must not exist)
- The system is **not already a bootc/ostree deployment** (checks for `/sysroot/ostree` and `/ostree/deploy`)
- Both `buildah` and `podman` binaries are present and functional
- `--image-ref` contains a `/` (basic registry reference sanity check)

### Phase 2 — Gather System Information

- Reads the running kernel version via `uname()`
- Verifies that `/boot/initramfs-<kver>.img` exists (the running initramfs that will be rescued before `/boot` is wiped)
- Checks whether `/usr/lib/modules/<kver>/initramfs.img` already exists in the expected bootc location

### Phase 3 — Create the OCI Snapshot Image

This phase uses `buildah` with the VFS storage driver (`--storage-driver vfs`) to
build an OCI image from the running filesystem. The VFS driver is required to avoid
overlay-on-btrfs kernel panics on Fedora 44 (kernel 6.19). A RAII guard ensures
`buildah rm` is called on any error path so no orphaned containers are left behind.

The phase has four sub-steps:

#### 3.1 Create an empty working container

```sh
buildah --storage-driver vfs from scratch
```

An empty "scratch" container is created — no base image, no parent layer. The
entire OS will be packed into a single layer.

#### 3.2 Snapshot the running filesystem (two-pass tar)

The root filesystem is archived into a temporary tar file written to `/var/tmp`
(persistent disk, not tmpfs) to avoid exhausting RAM in constrained VMs.

**Pass 1 — root filesystem with `--one-file-system`:**

```sh
tar --create --file=/var/tmp/bootc-snap-<nanoseconds>.tar \
    --one-file-system --sparse --acls --xattrs \
    --exclude=./proc  --exclude=./sys    --exclude=./dev \
    --exclude=./run   --exclude=./tmp    --exclude=./var/tmp \
    --exclude=./var/cache  --exclude=./var/log/journal \
    --exclude=./boot  --exclude=./sysroot --exclude=./ostree \
    --exclude=./var/lib/containers  --exclude=./afs \
    -C / .
```

`--one-file-system` prevents crossing mount point boundaries. Exit code ≤ 1 is
accepted because GNU tar exits with 1 for non-fatal "file changed while reading"
warnings on a live system.

**Pass 2 — same-block-device additional mount points (e.g. btrfs subvolumes):**

The code reads `/proc/mounts` to find the block device string for `/` (e.g.
`/dev/vda3`). Any other mount that shares that exact block device string but is not
already covered by `--one-file-system` (e.g. `/var`, `/home` on btrfs subvolumes)
is appended to the same tar with a path transform:

```sh
tar --append --file=/var/tmp/bootc-snap-<nanoseconds>.tar \
    --one-file-system --sparse --acls --xattrs \
    --transform='s|^\./|var/|' \
    -C /var .
```

Block device comparison uses the device string from `/proc/mounts` rather than
`st_dev` from `stat()` because on btrfs each subvolume reports a different `st_dev`
even though all subvolumes share one physical disk.

After both passes, the tar is unpacked into the working container:

```sh
buildah --storage-driver vfs add --quiet <container_id> /var/tmp/bootc-snap-<nanoseconds>.tar /
```

**What is captured vs. excluded:**

| Category | Disposition |
|---|---|
| `/proc`, `/sys`, `/dev` | Excluded — virtual kernel filesystems |
| `/run` | Excluded — transient runtime state |
| `/tmp`, `/var/tmp` | Excluded — temporary files |
| `/var/cache` | Excluded — regenerable caches |
| `/var/log/journal` | Excluded — large, regenerated on boot |
| `/boot` | Excluded — wiped and replaced by `to-existing-root` |
| `/sysroot`, `/ostree` | Excluded — ostree internals (absent on package-mode systems) |
| `/var/lib/containers` | Excluded — prevents recursive capture while buildah writes |
| `/afs` | Excluded — AFS placeholder; special inode causes btrfs kernel crashes during large tar writes |
| `/opt` | **Included** — third-party enterprise software |
| `/usr/lib/modules` | **Included** — kernel modules including DKMS out-of-tree modules |
| `/home`, `/root`, `/srv` | **Included** — user and service data (later converted to symlinks; see §3.3) |
| btrfs subvolumes on same device | **Included** — via pass 2 |

#### 3.3 Inject required files

A raw filesystem snapshot from a package-mode system is not yet a valid bootc
image. Several fixups are applied inside the buildah container:

**Initramfs relocation and rebuild**

The running kernel's initramfs lives at `/boot/initramfs-<kver>.img`. Because
`/boot` is excluded from the snapshot (and will be wiped during install), the
initramfs is first copied into the image at the path bootc expects:
`/usr/lib/modules/<kver>/initramfs.img`.

It is then rebuilt inside the container with dracut to add the `ostree` module
(which provides `ostree-prepare-root` and its shared library dependencies):

```sh
buildah run --env DRACUT_NO_XATTR=1 <container_id> -- \
    dracut --no-hostonly --force --add ostree \
    /usr/lib/modules/<kver>/initramfs.img <kver>
```

`DRACUT_NO_XATTR=1` suppresses SELinux xattr failures inside the unprivileged
buildah container environment.

**`prepare-root.conf`**

A minimal `/usr/lib/ostree/prepare-root.conf` is written into the image:

```ini
[sysroot]
readonly = true
```

This overrides any existing config from the package-mode system. If the running
system had `composefs.enabled = yes`, `ostree-prepare-root` would fail to find a
composefs image at boot (the ostree backend never creates one), fall back to legacy
bind-mount mode, and `bootc status` would report "not currently booted into an
OSTree system". The minimal config directs `ostree-prepare-root` down the modern
pivot-root path that writes the correct GVariant marker.

**`/ostree` symlink**

```sh
buildah run <container_id> -- ln -sf sysroot/ostree /ostree
```

**`/var` directory → symlink conversions**

A package-mode system has real directories at `/home`, `/root`, `/srv`, `/mnt`,
and `/media`. A properly built bootc image has these as symlinks into `/var` (as
installed by the ostree-specific build of the `filesystem` RPM). The snapshot
image must match this layout or those paths will be read-only after boot (they
would be frozen inside the immutable ostree image layer).

For each path, the logic is:

1. If the path is already a symlink → skip (idempotent)
2. Copy existing contents into the backing `/var/<subdir>` (preserves home directories, service data)
3. Remove the real directory
4. Create the symlink (e.g. `/home → var/home`)

| Symlink | Target |
|---|---|
| `/home` | `var/home` |
| `/root` | `var/roothome` |
| `/srv` | `var/srv` |
| `/mnt` | `var/mnt` |
| `/media` | `run/media` |

**Empty placeholder directories**

Directories excluded from the snapshot but needed at runtime are created empty:
- `/tmp` (mode 1777)
- `/var/tmp` (mode 1777)
- `/boot` (mode 755) — required by bootupctl
- `/sysroot` (mode 755) — ostree bind-mount target; also marked immutable post-install

**OCI image labels**

The following labels are stamped on the image:

| Label | Value |
|---|---|
| `org.opencontainers.image.created` | RFC 3339 timestamp |
| `org.opencontainers.image.description` | Snapshot description with hostname |
| `bootc.from-existing-root` | `true` |
| `bootc.source-kernel-version` | Running kernel version |
| `containers.bootc` | `1` ← **required** or `bootc install to-existing-root` rejects the image |

#### 3.4 Commit the container

```sh
buildah --storage-driver vfs commit --format oci <container_id> bootc-snapshot:latest
```

The working container is committed as a local OCI image in buildah/podman storage.

### Phase 4 — Push to Registry

Unless `--skip-push` is set, the image is pushed with zstd:chunked compression for
chunk-addressable deduplication on supporting registries:

```sh
podman push --compress-format zstd:chunked <local_name> <image_ref>
```

### Phase 5 — Install via `to-existing-root`

The final step runs `bootc install to-existing-root` inside a privileged podman
container, using the standard invocation pattern:

```sh
podman run --rm --privileged --pid=host --user=root:root \
    -v /dev:/dev \
    --security-opt label=type:unconfined_t \
    -v /:/target \
    -v /var/lib/containers:/var/lib/containers \
    <source_imgref> \
    bootc install to-existing-root \
        --source-imgref <source_imgref> \
        --target-imgref <registry_image_ref> \
        --acknowledge-destructive \
        --skip-fetch-check \
        [--cleanup] [--composefs-backend] [--root-ssh-authorized-keys ...]
```

- In normal mode, `<source_imgref>` is the registry reference.
- With `--skip-push`, `<source_imgref>` is `containers-storage:localhost/<local_name>`.
- `--target-imgref` is always set to the registry reference so future `bootc upgrade` contacts the correct registry.

After completion, the command either reboots (if `--reboot` was passed) or prints
instructions indicating the new system will be active after the next reboot, with
the old root filesystem accessible at `/sysroot`.

---

## Differences from Regular `bootc install`

| Aspect | `bootc install to-existing-root` (regular) | `bootc install from-existing-root` |
|---|---|---|
| Execution context | Inside a container (`podman run --privileged`) | Directly on the host |
| Source image | The running container image (already bootc-compatible) | **Created on-the-fly** by snapshotting the running package-mode system |
| Image format | Registry-pulled OCI image with proper ostree layout | Single-layer OCI scratch image; initramfs and ostree layout injected |
| Target system | An existing root (bootc or package-mode) | The running host |
| Registry push | Not required | Required (unless `--skip-push`) |
| External tool dependencies | podman only | **buildah** (image creation) + **podman** (installation container) |
| Initramfs | Already present at `/usr/lib/modules/<kver>/initramfs.img` | Rescued from `/boot/` and rebuilt with dracut `--add ostree` |
| Directory symlinks | Already correct in the image | `/home`, `/root`, `/srv`, `/mnt`, `/media` converted from real dirs to symlinks |
| PoC status | Stable, production-quality | **Experimental** (hidden from `--help`), integration test blocked by btrfs kernel crash on Fedora 44 |

---

## Integration Test Status

The integration test at `tests/from-existing-root/run` in the bootc repository
spins up a Fedora 44 KVM VM, runs the full conversion, reboots, and verifies
`bootc status`. The test is **partially working**:

| Phase | Status |
|---|---|
| VM setup, tool installation | Working |
| `buildah from scratch` | Working |
| Tar pass 1 (root snapshot) | Working (after fix to write tar to `/var/tmp` on disk) |
| Tar pass 2 (btrfs subvolumes) | Working (after fix to compare block device string, not `st_dev`) |
| `buildah add` (unpack tar into container) | **Blocked — kernel crash** |
| Commit, push, install, reboot, verify | Not reached |

**Root cause of blocker:** The Fedora 44 VM runs kernel 6.19, which has a
regression where large sequential writes (~1 GB+) to btrfs cause a hard guest
crash with no kernel panic message. The `buildah add` step, which extracts the
~1 GB root filesystem snapshot into VFS storage on the btrfs-formatted VM disk,
reliably triggers this crash.

A workaround (second ext4-formatted disk for `/var/lib/containers` and
`/var/tmp`) avoids the crash. Several longer-term options are tracked in
`tests/from-existing-root/STATUS.md`.

---

## Code Fixes Made During PoC Development

Several bugs were discovered and fixed during the PoC implementation:

1. **`st_dev` vs. block device string for btrfs subvolume detection** — `stat()` returns a different `st_dev` for each btrfs subvolume even though all subvolumes share a physical disk. Fixed to compare the device string from `/proc/mounts` instead.

2. **Tar exclude pattern anchoring** — GNU tar strips the leading `/` from archive member names when using `-C /`, so `--exclude=/proc` never matched. Fixed to use `--exclude=./proc` (with `./` prefix to match the archive layout).

3. **Circular tar append prevention** — When the intermediate tar archive lives on a btrfs subvolume that is also being archived in pass 2, the archive file itself gets included in the append, causing unbounded growth. Fixed by explicitly excluding the tar file path from each pass 2 invocation.

4. **Tar output location** — Writing the tar archive to `/var/tmp` (btrfs) triggers the kernel crash. Intermediate workaround writes to `/tmp` (tmpfs) for the test environment, but the production code uses `/var/tmp` as `/tmp` is typically limited in RAM-constrained VMs.

---

## Known Issues

<!-- The contents of KNOWN-ISSUES.md are included verbatim below -->

---

# Known Issues: `bootc install from-existing-root`

**Date:** 2026-06-17

---

## Issue 1: Incorrect root filesystem layout after conversion (missing `/var` symlinks)

### Symptom

After booting a system converted with `bootc install from-existing-root`, the root filesystem
contains real directories where a correctly-installed bootc system would have symlinks into `/var`:

| Path | Expected (bootc) | Actual (from-existing-root) |
|------|------------------|-----------------------------|
| `/home` | symlink → `var/home` | real directory |
| `/mnt` | symlink → `var/mnt` | real directory |
| `/srv` | symlink → `var/srv` | real directory |
| `/root` | symlink → `var/roothome` | real directory |
| `/media` | symlink → `run/media` | real directory |

### Root cause

These symlinks are not created by the `bootc install` process. They are a property of the
**container image** itself, provided by the distro's `filesystem` RPM. A bootc base image
(e.g. `quay.io/fedora/fedora-bootc:44`) ships an ostree-specific build of the `filesystem`
RPM that replaces these directories with symlinks into `/var`. A standard package-mode
Fedora/RHEL system ships the conventional `filesystem` RPM where these are real directories.

Because `bootc install from-existing-root` snapshots the running package-mode system verbatim
(via `tar` + `buildah add`), the resulting OCI image contains real directories for `/home`,
`/mnt`, `/srv`, `/root`, and `/media`. When this image is deployed by `bootc install
to-existing-root`, the deployed filesystem inherits those real directories and the system
ends up with a non-standard layout.

The `/ostree → sysroot/ostree` symlink is handled correctly today in `from_existing.rs`
(`inject_required_files`), but the `/var` family of symlinks is not.

### Impact

- `/home`, `/root`, `/srv`, `/mnt`, `/media` are read-only after boot (they are part of the
  immutable ostree image content), meaning user login, writable home directories, and service
  data directories will not work correctly.
- The system will not match the layout that bootc tooling (lints, upgrade machinery, etc.)
  expects, potentially causing subtle failures.

### Proposed fix

In `inject_required_files()` in `crates/lib/src/install/from_existing.rs`, after the existing
`/ostree → sysroot/ostree` symlink creation step, add logic to replace each real directory
with the correct symlink:

1. If the path is already a symlink, skip it (idempotent).
2. If the path is a non-empty real directory, move its contents into the corresponding `/var/`
   subdirectory first (preserving data — particularly important for `/home` and `/root`).
3. Remove the now-empty real directory.
4. Create the symlink (e.g. `ln -s var/home /home`).

This mirrors what the bootc-flavored `filesystem` RPM does in a proper base image, and is
consistent with how the `/ostree` symlink is already handled.

---

## Issue 2: No clear upgrade path (Fedora 43 → 44, or RHEL 9 → 10)

### Symptom

For a system installed via a conventional bootc base image, upgrading the OS major/minor
version is straightforward: update the `FROM` line in the Containerfile, rebuild, and push:

```dockerfile
# Before:
FROM quay.io/fedora/fedora-bootc:43
# After:
FROM quay.io/fedora/fedora-bootc:44
```

For a system converted with `from-existing-root`, **there is no Containerfile**. The image is
an opaque black-box snapshot of the original package-mode system. There is no base image layer
to update.

### Root cause

The `from-existing-root` path uses a `buildah from scratch` container — it has no parent
image. The resulting OCI image is a single large layer containing the entire OS filesystem.
There is no concept of "inherit from an upstream base and layer customizations on top."

When the user later tries to upgrade to the next Fedora release, they face these options, none
of which are simple:

1. **Re-run `from-existing-root` on the updated package-mode system.** This requires keeping
   the package-mode system around, performing a full DNF upgrade on it, then re-snapshotting.
   This defeats much of the purpose of converting to image mode.

2. **Build a new Containerfile-based image from scratch.** The user must reconstruct their
   package list and customizations manually. There is no automated tool to generate this from
   the snapshot image.

3. **Rebase onto a bootc base image.** Technically possible with `bootc switch`, but the
   image layers are incompatible (the snapshot is a scratch image, not derived from the target
   base), so this is effectively a full OS reinstall with manual data migration.

4. **Use `podman build --from`** to re-parent the snapshot layer onto a new base. This is
   fragile and produces an image where the upper layer (the snapshot) contains files that
   conflict with or duplicate files in the new base layer. Package versions, library ABIs,
   and SELinux policy may all diverge.

### Impact

Users who convert via `from-existing-root` are effectively locked into a manual upgrade
process that is significantly more complex than the one-line Containerfile change that is a
core value proposition of image mode. The "image" produced is not truly manageable in the
long-term image-mode sense.

### Potential mitigations

- **Generate a companion Containerfile** at conversion time. Even if imperfect, a
  Containerfile that approximates the system state (RPM package list + explicit non-RPM
  content layers) gives the user an upgrade path. Subsequent `bootc upgrade` runs could use
  this Containerfile as the build recipe. See the hybrid approach (Option C) in
  `TECHNICALL-FEASIBILITY.md`.

- **Document the limitation prominently.** Users should understand before converting that the
  resulting image is a migration artifact, not a long-term-maintainable bootc image. The
  intended next step is to migrate toward a proper Containerfile-based image.

- **`bootc switch` after stabilization.** After successfully booting the converted system,
  the user could work toward a proper `quay.io/fedora/fedora-bootc:44`-derived image and use
  `bootc switch <new-image>` to transition to it. This is the cleanest upgrade path but
  requires significant manual effort.
