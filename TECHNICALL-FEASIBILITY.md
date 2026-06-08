# Technical Feasibility: Package Mode → Image Mode (bootc) Conversion

**Author:** Chris Kyrouac (ckyrouac@redhat.com)  
**Date:** 2026-06-08  
**Related Jira:** [BIFROST-1189](https://redhat.atlassian.net/browse/BIFROST-1189) — Spike: Technical Feasibility Investigation  
**Related upstream issues:** bootc#1668, bootc#1656, bootc#1042  

---

## Executive Summary

Converting a live, arbitrary package-mode RHEL system to image-mode (bootc-managed) is **technically feasible** but far from trivial. A fully automated, one-shot "push-button" migration is achievable for sufficiently constrained system profiles (clean RPM-only content, standard filesystem layout), but requires careful engineering for real-world systems with arbitrary content. A production-grade tool will almost certainly need a two-phase design: first an **assessment/inspection phase** that classifies system content and surface incompatibilities, and then an optional **conversion phase** that executes the migration.

A rollback path into the original package-mode system is **technically possible** but requires deliberate engineering — the current `bootc install to-existing-root` wipes `/boot` and does not preserve a grub entry for the old system. Allowing rollback would require adding a third BLS bootloader entry pointing at the package-mode kernel and root, and carefully managing what happens to that entry across bootc updates.

---

## Table of Contents

1. [Background: How bootc Install Works Today](#1-background-how-bootc-install-works-today)
2. [Proposed High-Level Workflow](#2-proposed-high-level-workflow)
3. [Phase 1: Inspecting the Live System](#3-phase-1-inspecting-the-live-system)
4. [Phase 2: Creating the bootc Container Image](#4-phase-2-creating-the-bootc-container-image)
5. [Phase 3: Pushing to a Registry](#5-phase-3-pushing-to-a-registry)
6. [Phase 4: Installing onto the Running System](#6-phase-4-installing-onto-the-running-system)
7. [Bootloader Considerations and Rollback](#7-bootloader-considerations-and-rollback)
8. [Comprehensive Gotchas and Blockers](#8-comprehensive-gotchas-and-blockers)
9. [Image Creation Strategy: Options and Trade-offs](#9-image-creation-strategy-options-and-trade-offs)
10. [Post-Conversion Cleanup](#10-post-conversion-cleanup)
11. [Feasibility Verdict and Recommended Architecture](#11-feasibility-verdict-and-recommended-architecture)
12. [Open Questions for Upstream](#12-open-questions-for-upstream)

---

## 1. Background: How bootc Install Works Today

### 1.1 `bootc install to-existing-root`

This is the most relevant existing capability. When run (via `podman run --privileged ... <image> bootc install to-existing-root`), it:

1. **Wipes `/boot`** (and `/boot/efi`) and reinitializes the bootloader state via `bootupd`.
2. Writes the bootc image into an ostree repository structure at `/ostree/` on the existing root filesystem.
3. Creates a BLS (Boot Loader Specification) entry pointing to the new deployment.
4. Does **NOT** remove or touch anything else in the old root filesystem — the old `/`, `/var`, `/home`, `/opt`, etc. remain in place.
5. On first boot into the new system, the old root filesystem is accessible at `/sysroot` (the physical root).

This is the "alongside" install mode (`ReplaceMode::Alongside`). There is also a `bootc-destructive-cleanup.service` mechanism that can be triggered to clean up the old OS content on first boot.

### 1.2 `system-reinstall-bootc`

A higher-level wrapper around `bootc install to-existing-root` that:
- Pulls the specified bootc image
- Interactively collects SSH keys for post-reinstall access
- Constructs and runs the `podman run` command
- Triggers reboot

This is effectively already a "single command" tool for converting a live system — **but it requires the bootc image to already exist**. The missing piece for the package-to-image migration is the step that **creates** the bootc image from the running system's state.

### 1.3 What a bootc Image Requires

A valid bootc container image must contain:
- The kernel at `/usr/lib/modules/$kver/vmlinuz`
- The initramfs at `/usr/lib/modules/$kver/initramfs.img`
- Proper ostree prepare-root configuration at `/usr/lib/ostree/prepare-root.conf`
- `bootupd` and/or `systemd-boot` for bootloader management
- A valid SELinux policy (if SELinux is enabled)
- All OS content in `/usr` (with `/bin`, `/lib`, etc. being symlinks)

---

## 2. Proposed High-Level Workflow

The single-command UX goal would collapse four logical phases:

```
Inspect live system
    → Create bootc OCI image from system state
        → Push image to registry
            → bootc install to-existing-root (+ optional reboot)
```

In practice, for production safety, these phases should be independently pausable and inspectable by the user.

```
┌─────────────────────────────────────────────────────────────────┐
│                  Package-Mode RHEL System                       │
│                                                                 │
│  Step 1: Inspect                                                │
│  ─ rpm -qa, find non-RPM files, assess /etc drift, /var, /opt  │
│  ─ Classify content: "safe to migrate" vs "needs attention"    │
│                                                                 │
│  Step 2: Build OCI image                                        │
│  ─ Option A: Full filesystem snapshot (black-box layer)         │
│  ─ Option B: Regenerate from RPM list + layer customizations    │
│                                                                 │
│  Step 3: Push to registry                                       │
│  ─ skopeo copy, podman push, etc.                               │
│                                                                 │
│  Step 4: Install                                                │
│  ─ system-reinstall-bootc <image>                               │
│  ─ (wipes /boot, installs ostree, reboots)                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. Phase 1: Inspecting the Live System

### 3.1 What Needs to Be Inventoried

#### RPM-Managed Content
- Full package list: `rpm -qa --queryformat '%{NAME}-%{VERSION}-%{RELEASE}.%{ARCH}\n'`
- File integrity: `rpm -Va` — identifies modified RPM-owned files (config drift in `/etc`, corrupted binaries, etc.)
- RPMDB location: `/var/lib/rpm` — must be captured and must be consistent with installed content

#### Non-RPM Content (The Hard Part)
Non-RPM files fall into several categories that must be detected:

| Location | Typical Content | Migration Risk |
|----------|----------------|----------------|
| `/etc` | Modified config files, site-local configs | Medium — 3-way merge in bootc; if baked into image, will conflict |
| `/opt` | Third-party software (JBoss, Oracle, etc.) | High — read-only in bootc by default |
| `/usr/local` | Manually installed tools, scripts | Medium — bootc image makes this read-only unless /usr/local→/var/usrlocal symlink is set up |
| `/home`, `/root` | User data | Low — lives in `/var/home` equivalents after conversion, accessible at `/sysroot` |
| `/var` | Application data, databases, logs | Low — persists in physical root, accessible at `/sysroot/var` |
| `/srv`, `/data`, etc. | Application data directories | Medium — custom mountpoints must be defined in bootc image |
| Kernel modules in `/lib/modules` | Out-of-tree (DKMS) kernel modules | Very High — not part of container image kernel, need special handling |
| Python/pip packages in `/usr/lib/python*` or `/usr/local/lib` | pip-installed libraries | High — some may be RPM-installed, some not |
| npm global installs in `/usr/lib/node_modules` | Node.js packages | High |
| Manually unpacked tarballs | Any arbitrary content | High |

#### Detection Tools/Approach
```bash
# Find files not owned by any RPM:
comm -23 \
  <(find / -xdev -not -path '/proc/*' -not -path '/sys/*' \
           -not -path '/dev/*' -not -path '/run/*' \
           -not -path '/var/*' -not -path '/tmp/*' \
           -not -path '/home/*' -not -path '/root/*' \
      2>/dev/null | sort) \
  <(rpm -qla | sort) \
  | sort > /tmp/non-rpm-files.txt
```

This will produce a large list that needs further classification.

#### SELinux Context State
- Running `restorecon -Rn /` (dry-run) shows files with wrong contexts.
- After conversion, a full relabel is required on first boot.
- The bootc image must contain the SELinux policy that matches the content being installed.

#### Network Configuration
- NIC names, bond/team/bridge configurations, NetworkManager profiles under `/etc/NetworkManager/`
- Static IPs in `/etc/sysconfig/network-scripts/` (legacy) or NM keyfiles
- These **must** be preserved — losing network connectivity on first boot is catastrophic.

#### Active Services and Customizations
- `systemctl list-units --state=enabled` — custom `.service` files may live in `/etc/systemd/system/` (config-managed) or in `/usr/lib/systemd/system/` (package-managed)
- `/etc/cron.*`, `/var/spool/cron/` — cron jobs
- `/etc/sudoers.d/` — sudo rules

### 3.2 Compatibility Checks

The inspector must flag hard blockers:

1. **DKMS / out-of-tree kernel modules** — These are compiled against the running kernel and stored in `/lib/modules/$(uname -r)/extra/`. A bootc image ships its own kernel; the DKMS modules will not automatically transfer. The image's kernel must match or modules must be rebuilt.

2. **Live kernel patches** (kpatch) — Not compatible with the image-mode model as-is.

3. **Non-standard filesystem layouts** — If `/usr` is not a symlink forest (e.g., old-style separate `/usr` partition on a different device), or if the system uses a non-standard filesystem type for `/` that the bootc image's initramfs doesn't support.

4. **Encrypted filesystems** — LUKS setup needs to be reflected in the new bootloader configuration. The `to-existing-root` path inherits root kargs from `/proc/cmdline` which handles this, but complex setups (e.g., LUKS + LVM + multiple VGs) need verification.

5. **btrfs subvolumes** — If `/home` is a separate btrfs subvolume, it won't be automatically mounted in the new system unless defined in the bootc image.

---

## 4. Phase 2: Creating the bootc Container Image

This is the most architecturally significant decision point.

### 4.1 Option A: Full Filesystem Snapshot ("Black Box" Image)

**Approach:** Tar the running filesystem (excluding `/proc`, `/sys`, `/dev`, `/run`, `/var`, `/tmp`), import it as an OCI image layer using `buildah` or similar.

```bash
# Conceptual (not production-ready):
buildah from scratch
CONTAINER=$(buildah from scratch)
tar --exclude=/proc --exclude=/sys --exclude=/dev \
    --exclude=/run --exclude=/var --exclude=/tmp \
    --exclude=/boot --exclude=/sys \
    -cf - / | buildah add $CONTAINER - /
buildah commit $CONTAINER my-converted-system:latest
```

**Advantages:**
- Captures **everything** — including non-RPM content, manual changes to `/usr`, `/opt`, etc.
- No "what did I miss" risk for files outside standard locations
- Simple to implement the core mechanism

**Disadvantages:**
- **Huge image size** — a typical RHEL system is tens of GBs. An OCI image this size is impractical.
- **Single opaque layer** — no layer reuse, no efficient updates, no clear upgrade path. Every `bootc upgrade` would be a full re-download unless `zstd:chunked` is used with careful deduplication.
- **Contains cruft** — temporary files, stale cache, logs baked into the image `/usr`
- **No Containerfile** — the image has no build recipe. Future customizations require "black box" layering.
- **Timestamp zeroing** — ostree currently zeroes all file timestamps, which can confuse applications that check file modification times.
- **/etc handling conflict** — if `/etc` is baked into the image, bootc's 3-way merge will use the image's `/etc` as the "new default" and the machine's current `/etc` as the "deployed" state. The diff will effectively be zero (since the image's `/etc` IS the deployed `/etc`), which means it will work correctly for the first boot — but it also means you've baked machine-specific config into what should be a generic image.
- **RPMDB inconsistency** — if files have been modified, `rpm -Va` will report failures after conversion. The RPMDB won't match the reality (some files different from package).
- **Size problem**: A full snapshot can easily be 5-50 GB. This is a significant operational concern for registry storage and network transfer.

**Mitigation for size:** Use `zstd:chunked` compression with content-addressed deduplication. If the base RHEL image layers are already in the registry, only deltas need to be transferred. But this requires the registry and tooling to support it.

### 4.2 Option B: Regenerate from RPM Package List + Layer Customizations

**Approach:** 
1. Export the installed RPM package list
2. Build a new bootc image from the RHEL base bootc image using `FROM rhel-bootc:9.x` + `RUN dnf install -y <package-list>`
3. Layer customizations on top (non-RPM files, `/etc` overrides, etc.)

```dockerfile
FROM registry.redhat.io/rhel9/rhel-bootc:9.5
RUN dnf install -y \
    httpd \
    postgresql \
    custom-app-rpms \
    && dnf clean all
# Copy custom configs
COPY custom-etc/ /etc/
# Copy non-RPM content (third-party software in /opt, etc.)
COPY opt-content/ /opt/
```

**Advantages:**
- **Clean, updateable image** — standard Containerfile, proper layer structure
- **Small base image** — layers are shared with the upstream RHEL bootc base
- **Auditable** — the build process is documented
- **Correct RPM database** — packages match their installed state

**Disadvantages:**
- **Dependency on package availability** — packages must still be available in the configured repos. Custom/internal RPMs need to be in a reachable repo.
- **Version drift** — `dnf install httpd` may not install the exact same version that was running
- **Non-RPM content requires manual curation** — files installed outside RPM must be explicitly identified and copied
- **Config drift** — modified `/etc` files need to be carefully handled. Do you bake the current `/etc` into the image (making it machine-specific) or ship the default (losing customization)?
- **Build environment required** — needs a container build environment (buildah, podman) on or accessible to the running system

### 4.3 Option C: Hybrid Approach (Recommended)

A hybrid that uses the RPM list as the foundation but captures non-RPM content in additional layers:

**Layer 1:** `FROM rhel-bootc:9.x` — clean base  
**Layer 2:** Reinstall all RPM packages from the running system's RPM list  
**Layer 3:** Non-RPM content in `/opt`, `/usr/local`, etc.  
**Layer 4:** `/etc` customizations (machine-specific config, handled carefully)  

The key insight is that **`/etc` should NOT be baked into the base layers** if the goal is a reusable image. Machine-specific `/etc` content should either:
- Be injected post-install via the ostree deployment mechanism
- Be managed via a configuration management layer (Ignition, cloud-init, Ansible)
- Be committed to the image only for single-machine use cases

### 4.4 Kernel and Initramfs Considerations

**Critical:** The kernel in the package-mode system lives in `/boot/vmlinuz-$(uname -r)` with a corresponding initramfs. In a bootc image, the kernel must be at:
- `/usr/lib/modules/$kver/vmlinuz`
- `/usr/lib/modules/$kver/initramfs.img`

On a package-mode RHEL system, the RPM `kernel-$version` installs to `/boot/` and also populates `/usr/lib/modules/$kver/`. The kernel in the image must match what the system needs to boot, including:
- All kernel modules for the hardware
- The correct dracut-generated initramfs

When building Option B or C, if you install the same kernel RPM, the initramfs needs to be regenerated inside the container build (using `dracut`). This is non-trivial as dracut needs to know the hardware to include the right modules.

**DKMS modules are a hard blocker** — they are compiled for a specific running kernel and hardware combination. They cannot simply be copied into the image unless the image also re-compiles them (which requires headers, DKMS tooling, and the source).

---

## 5. Phase 3: Pushing to a Registry

This phase is straightforward given an OCI image is available:

```bash
podman push my-converted-system:latest registry.example.com/my-system:latest
# or
skopeo copy containers-storage:my-converted-system:latest \
    docker://registry.example.com/my-system:latest
```

**Considerations:**
- **Registry authentication** — credentials must be configured in the target image at `/etc/ostree/auth.json` for future `bootc upgrade` to work
- **Network access** — the running system needs network access to the registry
- **Image size** — a black-box image could be 5-50 GB. Using `zstd:chunked` is strongly recommended.
- **Air-gapped environments** — for systems without internet access, an on-premises registry is required. The bootc image pull secret must be pre-configured.

---

## 6. Phase 4: Installing onto the Running System

The existing `system-reinstall-bootc <image>` or `bootc install to-existing-root` handles this, with the following key behavior:

1. **`/boot` is wiped and reinitialized** — the old bootloader entries are gone
2. The new bootc image is pulled and written to an ostree repository in the existing root filesystem
3. A new BLS entry is created for the bootc deployment
4. On reboot:
   - The new bootc system boots
   - The old root filesystem content (everything except `/boot`) is accessible at `/sysroot`
   - `/var` from the old system is **NOT** automatically remounted — it exists at `/sysroot/var`

**Key command used by `system-reinstall-bootc`:**
```bash
podman run --rm --privileged \
    -v /dev:/dev \
    -v /var/lib/containers:/var/lib/containers \
    -v /:/target \
    --pid=host \
    --security-opt label=type:unconfined_t \
    <image> \
    bootc install to-existing-root \
    --root-ssh-authorized-keys /target/root/.ssh/authorized_keys \
    --cleanup
```

### 6.1 What Happens to Old System Data

| Old Location | After Reboot | Accessible Via |
|--------------|-------------|----------------|
| `/usr`, `/bin`, `/lib`, etc. | Replaced by bootc image | Not directly accessible (old content in `/sysroot/usr`) |
| `/etc` | Replaced by image's `/etc` (with 3-way merge) | `/sysroot/etc` for old config |
| `/var` | Remains at physical root | `/sysroot/var` |
| `/home` | Remains at physical root | `/sysroot/home` (needs manual remounting or symlink) |
| `/opt` | Remains at physical root | `/sysroot/opt` (needs manual remounting) |
| `/boot` | **WIPED** | Gone |

---

## 7. Bootloader Considerations and Rollback

### 7.1 Current Behavior: No Rollback to Package Mode

When `bootc install to-existing-root` runs, it:
1. Calls `bootupd backend install` (or equivalent) which **reinitializes** the EFI/BIOS boot structure
2. Writes a **new** GRUB configuration managed by bootc/ostree
3. Creates BLS entries in the new `/boot/loader/entries/`

The old package-mode bootloader entries are **completely gone**. There is no built-in mechanism to go back to the package-mode system.

### 7.2 Normal bootc Boot Entries (Post-Conversion)

After conversion, the BLS/GRUB configuration will have:
- **Entry 1 (current):** The newly installed bootc image deployment
- **Entry 2 (rollback):** The previous bootc deployment (standard bootc rollback)

The second entry only appears after a `bootc upgrade` — immediately after initial conversion there is only one entry.

### 7.3 Proposed: 3-Entry Configuration for Package Mode Rollback

To allow rollback to the original package-mode system, we would need:

```
BLS Entry 1: bootc current deployment      [default]
BLS Entry 2: bootc previous deployment     [bootc rollback]  
BLS Entry 3: RHEL package mode (old)       [emergency rollback]
```

**How this would work:**

Before wiping `/boot`, the conversion tool must:
1. Record the old system's kernel/initramfs paths, root=, and all kargs from `/proc/cmdline`
2. Copy the old kernel and initramfs from `/boot/` to a safe location (e.g., `/sysroot/boot-backup/` or embed them as part of the new `/boot/` layout before wiping)
3. After bootc installs and creates the new `/boot/`, create a third BLS entry that boots the package-mode system

**The BLS entry for package mode would look like:**
```
title RHEL 9 (Package Mode - Recovery)
linux /package-mode/vmlinuz-5.14.0-362.el9.x86_64
initrd /package-mode/initramfs-5.14.0-362.el9.x86_64.img
options root=UUID=<uuid> ro rhgb quiet
```

**Challenges with the rollback entry:**

1. **bootupd/bootc will not manage the package-mode entry.** Every `bootc upgrade` runs bootupd which may regenerate GRUB config and could potentially delete the custom third entry. This needs explicit protection.

2. **Root filesystem state divergence.** After booting into the new bootc system and running for a while, `/var`, `/etc`, and other data on the physical root will have changed. Booting back to the old kernel with the same root filesystem means the package-mode kernel will see a root that has been modified by the bootc system.

3. **BLS entry format compatibility.** The new GRUB installed by bootupd must be compatible with the format of the package-mode entry. This should generally work since BLS is a standard.

4. **GRUB menu visibility.** By default bootc/ostree systems may set `GRUB_TIMEOUT` to 0 or very short values, making the menu invisible. The rollback entry needs to be accessible.

5. **The bootloader itself changed.** If the new bootc image brings a different version of GRUB or a different bootloader (e.g., systemd-boot vs GRUB), the old package-mode BLS entry format may not be compatible.

### 7.4 Rollback Cleanup

Once the user has verified the bootc system is working correctly, the package-mode rollback entry should be removable:
- Remove the BLS entry file
- Remove the backed-up kernel/initramfs from `/boot/package-mode/`
- Optionally, run the equivalent of `bootc-destructive-cleanup` to remove old OS content from `/sysroot`

This cleanup is what `bootc-destructive-cleanup.service` already handles for the old root filesystem content (removing from `/sysroot`), but the bootloader entry cleanup would need to be added.

---

## 8. Comprehensive Gotchas and Blockers

### 8.1 The `/etc` Problem

This is one of the trickiest aspects of the conversion.

**Scenario:** A sysadmin has modified `/etc/sshd_config`, `/etc/httpd/conf/httpd.conf`, and `/etc/NetworkManager/system-connections/` on their package-mode system.

**In bootc's model:**
- The image ships a "default" `/etc` (based on what the packages install)
- Machine-specific `/etc` changes live in the deployed `/etc` (outside the image)
- On upgrade, a 3-way merge is performed

**Problem:** If you bake the current `/etc` (with all customizations) into the image:
- The image becomes machine-specific (not reusable)
- Future image updates will conflict with the baked-in customizations on the 3-way merge
- You lose the clean separation between "image state" and "machine state"

**If you don't bake `/etc` into the image:**
- The machine's customizations are lost during conversion (or need to be manually migrated post-reboot from `/sysroot/etc`)
- Network configuration loss on first boot is a catastrophic failure mode

**Recommended approach for a conversion tool:**
1. Generate a **configuration migration script** that copies key `/etc` files post-reboot from `/sysroot/etc`
2. For network config specifically, inject it into the ostree deployment directory before reboot (possible via `ostree admin --sysroot=/target --print-current-dir` approach documented in bootc docs)
3. For SSH keys: use `--root-ssh-authorized-keys` option in `bootc install to-existing-root`

### 8.2 `/var` Data Access

After conversion, all the old `/var` data is at `/sysroot/var`. But:
- The bootc system's `/var` is **separate** from the old `/var`
- Applications expecting data at `/var/lib/postgresql`, `/var/lib/mysql`, etc. won't find it
- Systemd mount units or `/etc/fstab` entries need to be created to remount the relevant parts of `/sysroot/var` or data needs to be physically migrated

This is documented in the bootc docs but is a significant operational gap for database-heavy systems.

### 8.3 Third-Party Software in `/opt`

Software installed to `/opt` (IBM WebSphere, Oracle Database, custom enterprise apps) poses special challenges:

- In bootc, `/opt` is **read-only** by default (part of the immutable image)
- If this software is baked into the image (Option A or C), it becomes part of the image, making the image huge and hard to maintain
- If not baked in, the software is inaccessible after conversion
- Solutions:
  - Use `ostree-state-overlay@opt.service` to enable a writable overlay on `/opt`
  - Use `root.transient = true` in `prepare-root.conf` for fully transient root
  - Symlink `/opt` → `/var/opt` and mount the old data at `/sysroot/var/opt` → `/var/opt`
  - Properly containerize the application

### 8.4 Out-of-Tree Kernel Modules (DKMS)

This is a **hard blocker** for many enterprise systems:
- Network drivers (e.g., proprietary NICs)
- Storage drivers (e.g., HBA firmware drivers)
- GPU drivers (NVIDIA)
- Virtualization modules (VirtualBox, VMware)

**No automatic solution exists.** Options:
1. Build the kernel modules into the bootc image at build time (requires build environment, DKMS source, kernel headers)
2. Use a logically-bound sidecar container that provides the kernel module
3. Require the user to resolve this before migration (inspection phase flags it as a blocker)

### 8.5 SELinux Relabeling

After conversion, the filesystem will need a full SELinux relabel because:
- The old system's SELinux labels may not match what the new bootc image's policy expects
- ostree performs its own SELinux labeling during deployment, but this only covers the `/usr` (image) content
- The `/etc` and `/var` that remain from the old system need to be relabeled

The bootc deployment already handles this for the image content. The physical root (`/sysroot`) content relabeling needs to happen via `restorecon -R /sysroot` or via a first-boot service.

### 8.6 Filesystem Compatibility

`bootc install to-existing-root` reuses the existing root filesystem. This means:
- The root filesystem type (xfs, ext4, btrfs) must be supported by the bootc image's initramfs
- **btrfs with subvolumes** is a special case: if `/home` or `/var` are separate btrfs subvolumes, they won't be automatically mounted in the bootc system
- Exotic filesystem stacks (GFS2, Ceph, etc.) are likely incompatible

### 8.7 `/usr` Must Survive Becoming Immutable

In a bootc system, `/usr` is the immutable image content. On a package-mode system, software may have written to:
- `/usr/local/bin` (manually installed tools)
- `/usr/share/` (documentation, config schemas)
- `/usr/lib/` (libraries outside RPM management)

All of this becomes read-only after conversion. The inspection phase must identify these files and the migration must either:
- Include them in the image (Option A or C)
- Migrate them to `/var` with appropriate symlinks
- Inform the user they will be inaccessible

### 8.8 Clock/Time and File Timestamps

ostree currently zeroes all file timestamps. This affects:
- Applications that check modification times for cache invalidation
- Configuration management tools that check `/etc` file mtimes
- Any `make`-like dependency resolution that depends on timestamps

This is a known bug tracked in bootc#20.

### 8.9 Machine-ID and Persistent State

The machine-id in `/etc/machine-id` is machine-specific. After conversion:
- The bootc image may have its own machine-id (or an empty one for generic images)
- The old machine-id can be injected into the deployment

The `system-reinstall-bootc` tool already handles this via the `--root-ssh-authorized-keys` mechanism, but the general state injection pattern needs to be applied to machine-id, network config, etc.

### 8.10 Subscription Manager and RHEL Entitlements

Red Hat subscriptions are tied to the system:
- `/etc/pki/entitlement/` — entitlement certificates
- `/etc/rhsm/` — Red Hat Subscription Manager configuration

These must be preserved across the conversion. The bootc image may have a different approach to subscription management (e.g., a pull secret embedded in the image for registry access). This interaction needs careful design.

### 8.11 Cgroups and systemd Unit State

- `systemctl enable` state lives in `/etc/systemd/system/` symlinks — this is in the `/etc` layer and needs to be migrated
- If the unit files themselves are in `/etc/systemd/system/` (not `/usr/lib/systemd/system/`), they may be lost if `/etc` isn't carefully migrated

### 8.12 Applications Writing to `/usr`

Some "enterprise" software (Oracle, SAP, IBM middleware) installs directly to `/usr` outside of RPM. After conversion, these paths are immutable. The only solutions are:
1. Bake into the image (Option A/C)
2. Enable transient root (`root.transient = true`)
3. Use the state overlay mechanism

---

## 9. Image Creation Strategy: Options and Trade-offs

### Decision Matrix

| Criteria | Option A: Full Snapshot | Option B: RPM Rebuild | Option C: Hybrid |
|----------|------------------------|----------------------|-----------------|
| Captures non-RPM content | ✅ Yes | ❌ No | ⚠️ Manual |
| Image size | ❌ Very large | ✅ Small | ⚠️ Medium |
| Updateable via `bootc upgrade` | ⚠️ Only full pulls | ✅ Layer reuse | ✅ Layer reuse |
| Has a Containerfile | ❌ No | ✅ Yes | ✅ Yes |
| Correctness (RPM consistency) | ⚠️ May have drift | ✅ Clean | ✅ Clean |
| Complexity to implement | ✅ Simple | ⚠️ Medium | ❌ Complex |
| Risk of missing something | ✅ Low | ❌ High | ⚠️ Medium |
| Suitable for production ops | ❌ No | ✅ Yes | ✅ Yes |

### Recommendation

For the **"Type A" (Toyota push-button)** use case: Start with **Option A (full snapshot)** as the mechanism, but:
- Apply filesystem filters to reduce size (exclude `/tmp`, `/var/cache`, `/var/log`, build artifacts)
- Use `zstd:chunked` for efficient layer sharing
- Generate a companion Containerfile that documents what was captured
- Flag this as a "migration image" that should eventually be replaced with a proper Containerfile-based image

For the **"Type B" (analyze then convert)** use case: Use **Option C (hybrid)** where the inspection phase drives the Containerfile generation.

### Generating a Containerfile

Even for Option A (black box), generating an accompanying Containerfile is valuable:

```dockerfile
# Auto-generated by rhel-package-to-image-mode
# Source system: hostname.example.com
# Converted: 2026-06-08
# WARNING: This is a migration snapshot. Review and replace with a proper Containerfile.

FROM registry.redhat.io/rhel9/rhel-bootc:9.5

# RPM packages installed on source system:
# (see packages.txt for full list)
RUN dnf install -y $(cat /tmp/packages.txt) && dnf clean all

# Non-RPM content detected:
# /opt/oracle-db - MANUALLY COPY REQUIRED
# /usr/local/bin/custom-tool - included via COPY below

COPY rootfs-overlay/ /

# Machine-specific config - REVIEW BEFORE USING AS BASE IMAGE
# Consider moving to runtime configuration (cloud-init, Ignition, etc.)
```

---

## 10. Post-Conversion Cleanup

### 10.1 What Needs Cleaning

After reboot into the new bootc system:
- The old OS content (RPMs, old `/usr`, old kernel in `/sysroot/usr`) wastes significant disk space
- The old `/boot` content (backed up kernel for rollback) can be removed after rollback window expires
- `/sysroot/var/cache`, `/sysroot/var/tmp`, etc. can be cleaned

### 10.2 The `bootc-destructive-cleanup.service` Mechanism

This already exists: when `--cleanup` is passed to `bootc install to-existing-root`, it creates a flag file (`/etc/bootc-destructive-cleanup`) that triggers a systemd service on first boot.

The service runs a distribution-specific script (e.g., `fedora-bootc-destructive-cleanup`) that removes old OS content from `/sysroot`.

For the RHEL migration tool, this script needs to:
1. Clean old RPM content from `/sysroot/usr` (now redundant with bootc image)
2. Clean `/sysroot/boot-backup/` (old kernel for package-mode rollback entry) — but only after user explicitly confirms no rollback is needed
3. Preserve `/sysroot/var` and `/sysroot/home` (user data)
4. Preserve `/sysroot/etc` (for reference and configuration migration)

### 10.3 Rollback Window Management

The conversion tool should provide a clear "finalize" step:
```bash
rhel-convert-to-image-mode finalize
# This:
# 1. Removes the package-mode BLS entry
# 2. Removes /boot/package-mode/ (old kernel backup)
# 3. Triggers destructive cleanup of old root content
# 4. Optionally removes the rollback bootc deployment
```

---

## 11. Feasibility Verdict and Recommended Architecture

### 11.1 Feasibility

**Overall: Feasible with significant engineering effort and well-defined scope.**

| Component | Feasibility | Effort |
|-----------|-------------|--------|
| Inspection/inventory of running system | ✅ High | Medium |
| Creating black-box OCI image | ✅ High | Medium |
| Creating Containerfile-based image | ⚠️ Medium | High |
| Handling non-RPM content | ⚠️ Medium | High |
| Bootloader rollback to package mode | ✅ Possible | Medium |
| Automated /etc migration | ⚠️ Medium | High |
| DKMS/out-of-tree kernel modules | ❌ Low (hard blocker) | Very High |
| Zero-downtime conversion | ❌ Not possible | N/A |

### 11.2 Recommended Tool Architecture

```
rhel-package-to-image-mode
├── assess          # Phase 1: Inspect system, generate report
│   ├── --output-report report.json
│   └── --output-containerfile Containerfile.suggested
├── convert         # Phase 2: Create image, push, install
│   ├── --image-ref registry.example.com/my-system:latest
│   ├── --strategy [snapshot|rebuild|hybrid]
│   ├── --preserve-rollback     # Keep package-mode boot entry
│   └── --auto-reboot
└── finalize        # Phase 3: Remove old content after verified bootc boot
    ├── --remove-rollback-entry
    └── --cleanup-old-root
```

### 11.3 Two User Journeys

**Journey A: "Just convert it" (Type A / Toyota)**
```bash
# Single command, maximum automation
rhel-package-to-image-mode convert \
    --image-ref registry.example.com/my-system:latest \
    --preserve-rollback \
    --auto-reboot
```
After reboot, verify, then:
```bash
rhel-package-to-image-mode finalize
```

**Journey B: "Analyze then convert carefully" (Type B)**
```bash
# Step 1: Get a full assessment report
rhel-package-to-image-mode assess --output-report my-system-report.json

# Review report, fix blockers (DKMS, non-RPM content, etc.)

# Step 2: Review generated Containerfile and customize
rhel-package-to-image-mode assess --output-containerfile Containerfile
vim Containerfile

# Step 3: Build and push the image
podman build -t registry.example.com/my-system:latest .
podman push registry.example.com/my-system:latest

# Step 4: Convert
rhel-package-to-image-mode convert \
    --image-ref registry.example.com/my-system:latest \
    --preserve-rollback

# Step 5: Reboot, verify

# Step 6: Finalize
rhel-package-to-image-mode finalize
```

---

## 12. Open Questions for Upstream

The following questions should be raised in a bootc upstream issue (as specified in the Jira spike):

1. **Should `bootc install to-existing-root` optionally preserve the old bootloader entry?** This would require saving the old kernel/initramfs and creating a BLS entry. The tool would need to protect this entry from being overwritten by future `bootupd` runs.

2. **What is the recommended mechanism for injecting `/etc` configuration into an ostree deployment at install time?** The current approach (using `ostree admin --sysroot=... --print-current-dir` to find the deployment dir) works but is fragile. A supported bootc API for "inject config before first boot" is needed.

3. **Is there appetite for a `bootc convert` command** that takes a running package-mode system and performs the full conversion workflow natively (without requiring a container image to already exist)? This would be the ultimate "push button" UX.

4. **How should DKMS / out-of-tree kernel modules be handled in a migration context?** Is there a supported mechanism for logically-bound sidecar containers that provide kernel modules?

5. **What is the story for `/var` data migration?** Should the conversion tool automatically create `systemd.mount-extra` kargs or systemd mount units for common `/var` subdirectory patterns found in the old system?

6. **Black box image size and `zstd:chunked`:** Is there tooling guidance for creating large snapshot-based images with efficient deduplication against a base RHEL bootc image?

7. **Should the inspection phase be integrated into `bootc container lint`** or be a separate pre-migration assessment tool? There is existing work in BIFROST-1097 for a Phase 1 assessment tool.

---

## Appendix: Key bootc Source Code References

| File | Relevance |
|------|-----------|
| `crates/lib/src/install.rs` | Core install logic, `ReplaceMode::Alongside`, `install_to_existing_root()` |
| `crates/lib/src/bootloader.rs` | bootupd and systemd-boot installation |
| `crates/system-reinstall-bootc/src/main.rs` | The `system-reinstall-bootc` tool |
| `systemd/bootc-destructive-cleanup.service` | Post-conversion cleanup service |
| `docs/src/bootc-install.md` | Comprehensive install documentation |
| `docs/src/filesystem.md` | `/etc`, `/var`, `/usr`, `/opt` behavior in bootc |

## Appendix: Relevant Upstream Discussions

- **bootc#1668** — RFC: "light" bootc mode with persistent rw overlay
- **bootc#1656** — Add `bootc uninstall` (reverse path)
- **bootc#1042** — Mutable bootc operation
- **bootc#20** — Unified storage (also tracks timestamp zeroing bug)
