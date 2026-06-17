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
