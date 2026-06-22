# Bootloader Considerations: Package-Mode Rollback Entry

**Date:** 2026-06-22

---

## Overview

When `bootc install to-existing-root` runs, it wipes `/boot` and installs a fresh bootloader
managed by bootupd and ostree. The original package-mode system's boot entries are gone.
If the new bootc system turns out to be broken or incomplete, there is no automated path
back to the original OS.

This document covers:

1. How the bootc/ostree/bootupd bootloader stack is divided
2. What is wiped and when
3. How to preserve the package-mode kernel and initramfs before the wipe
4. How to add a third BLS entry for the package-mode system alongside the two normal
   bootc entries, without modifying bootupd or bootc
5. The survivability of that entry across `bootc upgrade` and `bootc rollback`
6. The one real risk and how to mitigate it

---

## How the Bootloader Stack Is Divided

Three components are involved. Understanding who owns what is essential before adding
anything.

### bootupd

bootupd installs and manages the **bootloader binaries and static GRUB configuration**:

- `/boot/efi/EFI/<vendor>/shimx64.efi`, `grubx64.efi` — EFI binaries
- `/boot/grub2/grub.cfg` — static GRUB config; contains `insmod blscfg` which tells GRUB
  to enumerate all `.conf` files in `loader/entries/`
- `/boot/grub2/grubenv` — GRUB environment block (tracks boot counters, etc.)
- `/boot/grub2/bootuuid.cfg` — `set BOOT_UUID=<uuid>` so GRUB can locate `/boot`
- `/boot/bootupd-state.json` — bootupd's own tracking state

**bootupd does not touch `/boot/loader/entries/` at all.** It has no logic to enumerate,
create, or delete BLS entry files.

### ostree

ostree owns the **BLS entry files** and the `loader` symlink:

- `/boot/loader/entries/ostree-<N>-<stateroot>.conf` — one file per active deployment
- `/boot/loader` → `loader.0` or `loader.1` — atomic symlink ostree flips on each deploy
- `/boot/loader.0/` and `/boot/loader.1/` — staging directories ostree alternates between
- `/boot/ostree/` — kernel and initramfs blobs referenced by the BLS entries

ostree only reads and writes files named `ostree-*.conf` in `loader/entries/`. The filter
is explicit in the source (`loader_entries.rs:209`):

```rust
if !file_name.starts_with("ostree-") || !file_name.ends_with(".conf") {
    continue;
}
```

Any `.conf` file not matching `ostree-*.conf` is completely invisible to all ostree code
paths.

### GRUB

GRUB reads **all** `.conf` files in `loader/entries/` via the `blscfg` module loaded by
the static `grub.cfg` that bootupd installs. It does not distinguish between ostree-managed
and hand-written entries. A `pkgmode-rollback.conf` file in that directory will be
presented in the boot menu automatically.

---

## Normal Post-Install State: Two Entries

After `bootc install to-existing-root` and the first `bootc upgrade`, the normal state is
two BLS entries:

```
/boot/loader/entries/ostree-2-default.conf   ← current deployment (boots by default)
/boot/loader/entries/ostree-1-default.conf   ← rollback deployment
```

`bootc rollback` swaps which of these is the default. It does this by reordering the
deployment array and regenerating the `loader/entries/` directory — it does not modify BLS
file content, it just changes which entry sorts first.

After the initial install (before the first upgrade) there is only one entry. The rollback
slot becomes populated after the first `bootc upgrade`.

---

## What Is Wiped and When

`bootc install to-existing-root` wipes `/boot` in `clean_boot_directories()`
(`install.rs:2346`), which runs **before** ostree deploys the image or bootupd installs
anything. On a non-ostree (package-mode) source system, it removes everything in `/boot`
including any existing kernel, initramfs, grub config, and BLS entries. The ESP
(`/boot/efi`) is also completely wiped.

This wipe happens early in the pipeline:

```
clean_boot_directories()     ← /boot and /boot/efi wiped here
initialize_ostree_root()     ← ostree repo initialised
install_container()          ← image deployed; ostree-*.conf entries written
install_via_bootupd()        ← shim/grub EFI binaries and grub.cfg written
```

The kernel and initramfs that need to be preserved for the rollback entry must therefore
be saved **before** calling `bootc install`.

---

## Preserving the Package-Mode Kernel and Initramfs

Before running `bootc install from-existing-root --image <ref>` (or `bootc install
to-existing-root`), save the running kernel and initramfs to a location outside `/boot`:

```bash
KVER=$(uname -r)
mkdir -p /var/lib/pkgmode-rollback

# Kernel — may be at /boot/vmlinuz-$KVER or /boot/vmlinuz
cp /boot/vmlinuz-${KVER} /var/lib/pkgmode-rollback/vmlinuz

# Initramfs
cp /boot/initramfs-${KVER}.img /var/lib/pkgmode-rollback/initramfs.img

# Root kernel arguments from the running system
cat /proc/cmdline > /var/lib/pkgmode-rollback/kargs.txt

echo "Saved kernel ${KVER} to /var/lib/pkgmode-rollback/"
```

`/var` is excluded from the `bootc install` wipe (only `/boot` is wiped) and persists on
the physical root, accessible at `/sysroot/var` in the booted bootc system. Using
`/var/lib/pkgmode-rollback` as the stash location means the saved files survive the install
and are still there after reboot.

After the install completes but before rebooting, copy the saved files into `/boot` and
write the BLS entry (see next section). At that point `/boot` is the newly-written bootc
`/boot`, fully under ostree/bootupd control.

---

## Adding the Third BLS Entry

After `bootc install` finishes but before the first reboot, the deployment is staged in
`/boot/loader/entries/` and the bootloader is installed. This is the window to add the
package-mode entry.

### Step 1: Install the kernel and initramfs

```bash
mkdir -p /boot/pkgmode-rollback
cp /var/lib/pkgmode-rollback/vmlinuz    /boot/pkgmode-rollback/vmlinuz
cp /var/lib/pkgmode-rollback/initramfs.img /boot/pkgmode-rollback/initramfs.img
```

### Step 2: Capture the original root arguments

The original kernel command line is in `/var/lib/pkgmode-rollback/kargs.txt` (saved above).
You want the `root=` and any filesystem-specific arguments. Strip runtime-only args like
`BOOT_IMAGE=` that are specific to the old bootloader invocation:

```bash
ORIG_KARGS=$(cat /var/lib/pkgmode-rollback/kargs.txt \
    | sed 's/BOOT_IMAGE=[^ ]*//' \
    | tr -s ' ')
```

### Step 3: Write the BLS entry

```bash
# Determine which loader directory is currently active
LOADER_DIR=$(readlink /boot/loader)   # e.g. "loader.1"

cat > /boot/${LOADER_DIR}/entries/pkgmode-rollback.conf << EOF
title Previous OS — package-mode rollback
sort-key zz-pkgmode
linux /pkgmode-rollback/vmlinuz
initrd /pkgmode-rollback/initramfs.img
options ${ORIG_KARGS}
EOF
```

The `sort-key: zz-pkgmode` field is the BLS standard mechanism for controlling menu order.
`zz-` ensures this entry sorts after all `ostree-*` entries and appears last in the boot
menu, so the bootc system remains the default.

GRUB reads this file automatically via the `blscfg` directive in the static `grub.cfg`
that bootupd wrote. No changes to GRUB configuration are needed.

---

## Survivability Across `bootc upgrade` and `bootc rollback`

### Against ostree operations

ostree only reads and writes files named `ostree-*.conf`. A file named
`pkgmode-rollback.conf` is completely invisible to all ostree code paths — it will never
be read, modified, or deleted by ostree regardless of how many `bootc upgrade` or
`bootc rollback` operations are performed.

### Against bootupd operations

bootupd manages EFI binaries and static GRUB config files. It has no awareness of
`loader/entries/` whatsoever. A bootupd update cannot affect the rollback entry.

### The one real risk: the `loader.N` directory rotation

This is the only genuine threat to the entry's survival and must be handled explicitly.

ostree manages `/boot/loader` as a symlink that alternates between `loader.0` and
`loader.1`. When a new deployment is created, ostree:

1. Creates a new `loader.N/entries/` directory
2. Populates it with `ostree-*.conf` files for the new set of deployments
3. Atomically flips the `/boot/loader` symlink to point at the new `loader.N`

The new `loader.N/entries/` directory is created fresh from the ostree deployment list. It
does **not** copy non-`ostree-*` files from the previous `loader.N`. After the first
`bootc upgrade` following the migration, `pkgmode-rollback.conf` will be in the old
(now inactive) `loader.N` but not in the new active one, and it will disappear from the
GRUB menu.

### Mitigation: a persistence service

The solution is a small systemd service that runs after each boot and ensures the
`pkgmode-rollback.conf` file exists in the currently active `loader/entries/` directory:

```ini
# /etc/systemd/system/pkgmode-rollback-entry.service
[Unit]
Description=Ensure package-mode rollback BLS entry is present
ConditionPathExists=/boot/pkgmode-rollback/vmlinuz
After=local-fs.target

[Service]
Type=oneshot
ExecStart=/usr/local/bin/ensure-pkgmode-bls-entry
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```bash
#!/usr/bin/bash
# /usr/local/bin/ensure-pkgmode-bls-entry
set -euo pipefail

ENTRY=/boot/loader/entries/pkgmode-rollback.conf

if [[ -f "${ENTRY}" ]]; then
    exit 0
fi

ORIG_KARGS=$(cat /var/lib/pkgmode-rollback/kargs.txt \
    | sed 's/BOOT_IMAGE=[^ ]*//' | tr -s ' ')

cat > "${ENTRY}" << EOF
title Previous OS — package-mode rollback
sort-key zz-pkgmode
linux /pkgmode-rollback/vmlinuz
initrd /pkgmode-rollback/initramfs.img
options ${ORIG_KARGS}
EOF

echo "Restored pkgmode-rollback BLS entry."
```

This service is idempotent — it only writes the file if it is missing. It runs on every
boot, so even after a `bootc upgrade` rotates the `loader.N` directory the entry is
recreated before the system is fully up.

This service and script should be baked into the inspectah-generated Containerfile as part
of the `--migration` mode, so they are present in the bootc image from the start.

---

## What the Modified `from-existing-root` Should Do

The kernel/initramfs preservation and BLS entry creation fit naturally into the modified
`from-existing-root` pipeline described in [HYBRID.md](HYBRID.md):

```
Phase 1: Save running kernel, initramfs, and kargs to /var/lib/pkgmode-rollback/

Phase 2: Run bootc install to-existing-root with the inspectah-built image
          → /boot is wiped and rebuilt by ostree + bootupd

Phase 3: Copy saved kernel/initramfs into /boot/pkgmode-rollback/

Phase 4: Write /boot/loader/entries/pkgmode-rollback.conf

Phase 5: Reboot
          → GRUB shows three entries:
              1. Fedora Linux (bootc) — current   [default]
              2. Fedora Linux (bootc) — rollback
              3. Previous OS — package-mode rollback
```

Phase 4 must happen before the reboot because the entry needs to be in the currently-active
`loader.N/entries/` directory. Writing it post-reboot would require the persistence service
to create it, which works but means the first boot after migration has no rollback entry
visible until the service runs.

---

## Using the Rollback Entry

On failure, interrupt the boot process (hold `Shift` on BIOS or `Esc` on EFI to show the
GRUB menu, or set `GRUB_TIMEOUT` to a positive value during migration). Select
"Previous OS — package-mode rollback" to boot the original package-mode kernel against the
original root filesystem.

Because `/boot` was wiped and replaced by the bootc install, the package-mode rollback
entry boots the old kernel but into the same physical root filesystem. The old `/var`,
`/etc`, `/home`, and `/opt` are all intact at the physical root. The package-mode system
is recoverable.

Note that any changes made to `/var` or `/etc` by the bootc system between migration and
rollback will be visible when booting the package-mode entry, because they share the same
physical filesystem. This is generally acceptable for a rollback scenario (the data is
consistent), but the operator should be aware of it.

---

## Cleanup: Removing the Rollback Entry

Once the operator has verified the bootc system is working correctly and rollback is no
longer needed:

```bash
# Remove the rollback BLS entry
rm /boot/loader/entries/pkgmode-rollback.conf

# Remove the saved kernel and initramfs from /boot
rm -rf /boot/pkgmode-rollback/

# Remove the saved files from /var
rm -rf /var/lib/pkgmode-rollback/

# Disable and remove the persistence service
systemctl disable pkgmode-rollback-entry.service
rm /etc/systemd/system/pkgmode-rollback-entry.service
rm /usr/local/bin/ensure-pkgmode-bls-entry
systemctl daemon-reload

# Now safe to run bootc cleanup
bootc-destructive-cleanup   # or equivalent
```

After removing the BLS entry, the next `bootc upgrade` will rotate `loader.N` as normal
and the entry will not be recreated (since `/boot/pkgmode-rollback/vmlinuz` no longer
exists, the `ConditionPathExists=` in the service unit will prevent it from running).

---

## Summary

| Question | Answer |
|---|---|
| Does bootupd need to be modified? | No — bootupd does not touch `loader/entries/` |
| Does ostree need to be modified? | No — ostree ignores non-`ostree-*` BLS files |
| Does GRUB need to be modified? | No — GRUB already reads all `.conf` files in `loader/entries/` |
| Will `bootc upgrade` delete the entry? | Not directly — but `loader.N` rotation will make it disappear without the persistence service |
| Will `bootc rollback` affect the entry? | No — rollback only reorders ostree deployments |
| Is there upstream support for this? | No built-in mechanism, but the architecture permits it cleanly. The bootc source contains a `TODO` comment acknowledging this gap (`install.rs:2322`) |
