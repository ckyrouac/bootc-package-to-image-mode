# Hybrid Migration: inspectah + `bootc install from-existing-root`

**Date:** 2026-06-22

---

## Overview

The two migration approaches explored in this repo each have a different strength and a
different weakness:

| Approach | Strength | Weakness |
|---|---|---|
| [inspectah](INSPECTAH.md) | Clean, reproducible Containerfile; proper layer structure; long-term maintainable image | Non-RPM files, mutable state, and `/var` data are not captured |
| [from-existing-root](FROM-EXISTING-ROOT.md) | Captures the full running system including all state; one command | Black-box snapshot; no upgrade path; image is a dead end |

The hybrid strategy combines them: use inspectah to build a clean, fleet-ready base image
derived from a bootc base, then use a modified `from-existing-root` path to install that
image onto the running host while preserving or migrating the mutable state that inspectah
did not capture.

The result is a system that:
- Boots from a proper `FROM <bootc-base>` derived image with a real Containerfile and a
  real upgrade path
- Retains all application data, user home directories, and runtime state from the original
  package-mode system
- Has a clear answer to "how do I upgrade this to the next OS version?"

---

## High-Level Workflow

```
Step 1: Run inspectah on the package-mode host
         → generates Containerfile + config tree

Step 2: Review and edit the Containerfile
         → resolve FIXME stubs, scrub host-specific files

Step 3: Build and push the image to a registry

Step 4: Run bootc install to-existing-root with the new image
         → wipes /boot, writes ostree deployment
         → mutable state from old root preserved or migrated
            (see "State Preservation Strategies" below)

Step 5: Reboot into the new bootc system

Step 6: Verify, then clean up old root content
```

The key difference from the plain inspectah workflow is step 4: rather than the operator
manually running `bootc install to-existing-root` and accepting that `/var` data will be
stranded at `/sysroot/var`, the installation step actively handles state migration.

---

## What "Mutable State" Means Here

inspectah produces a Containerfile that builds a clean image from the base OS up. It
captures:

- RPM packages
- `/etc` config files (as `COPY` instructions)
- systemd service state
- Users, cron jobs, firewall rules, kernel args, etc.

It does **not** capture:

| Category | Examples | Why not in the image |
|---|---|---|
| Application databases | PostgreSQL `/var/lib/pgsql`, MySQL `/var/lib/mysql` | Mutable runtime data; changes constantly |
| Application data dirs | `/var/lib/redis`, `/var/lib/gitea`, `/srv/www` | Same |
| User home directories | `/home/alice`, `/home/bob` | User-specific; large; not image content |
| Log files | `/var/log/` | Ephemeral |
| Runtime secrets | `/etc/pki/entitlement`, TLS certs placed manually | Host-specific |
| Non-RPM software | `/opt/oracle`, `/usr/local/bin/mytool` | Advisory stubs only in Containerfile |

After a plain `bootc install to-existing-root`, all of this ends up stranded at `/sysroot`
(the physical root, now behind the ostree overlay). The applications in the new bootc image
start fresh with empty `/var` and cannot find their data.

The hybrid approach solves this.

---

## State Preservation Strategies

This is the open design space. The problem is: how does the new bootc system find the data
that the old package-mode system left on disk? Several strategies are possible, each with
different trade-offs.

### ~~Strategy A: Bind-mount inheritance via `systemd.mount` units~~ (rejected)

> **Rejected:** Keeping permanent `.mount` units that point at `/sysroot/var/...` is not
> sustainable. It prevents ever running `bootc-destructive-cleanup`, ties the image to the
> physical layout of one specific host's pre-migration root, and means the system can never
> be cleanly re-deployed from the image alone. The `/sysroot` dependency would have to be
> carried forward indefinitely or the system breaks.

**Idea:** Before running `bootc install to-existing-root`, generate systemd `.mount` units
that bind-mount the relevant subdirectories of the old root (`/sysroot/var/...`) into the
correct locations in the new bootc system's `/var`.

```ini
# /etc/systemd/system/var-lib-pgsql.mount  (baked into the bootc image)
[Unit]
Description=PostgreSQL data from pre-migration root
Before=postgresql.service
ConditionPathExists=/sysroot/var/lib/pgsql

[Mount]
What=/sysroot/var/lib/pgsql
Where=/var/lib/pgsql
Type=none
Options=bind

[Install]
WantedBy=multi-user.target
```

inspectah already knows which services are running and what data directories they use. It
could generate these `.mount` units as part of the Containerfile output (a new `--migration`
mode), and `bootc install` would carry them into the new deployment.

**Pros:**
- No data copying — the data stays in place on the physical disk
- Works immediately on first boot
- Reversible: remove the mount unit and the old data is back at `/sysroot/var/...`

**Cons:**
- The old root content at `/sysroot` must not be cleaned up (cannot use `--cleanup` flag)
- Creates a long-term dependency on the physical layout of the pre-migration root
- If the user later runs `bootc-destructive-cleanup`, the data disappears
- The mount unit encodes a path (`/sysroot/var/lib/pgsql`) that is only meaningful on this
  specific host — the image is no longer generic

**Best for:** Quick single-machine migrations where the old root disk stays in place
indefinitely.

---

### ~~Strategy B: Physical data migration on first boot~~ (rejected)

> **Rejected:** A first-boot rsync is not atomic. If the service fails or is interrupted
> mid-copy, the system is left in a partially migrated state with data split across
> `/sysroot/var` and `/var` — difficult to reason about and potentially corrupted from the
> application's perspective. File ownership and SELinux labels also cannot be guaranteed
> correct after a blind copy across filesystem boundaries, and the approach requires 2×
> disk space to be available at migration time.

**Idea:** A first-boot service, generated by inspectah and baked into the image, runs once
after the first reboot and physically copies (or moves) data from `/sysroot/var/...` into
`/var/...` in the new bootc filesystem.

```ini
# /etc/systemd/system/bootc-migration-data.service
[Unit]
Description=Migrate application data from pre-migration root
Before=postgresql.service redis.service
ConditionPathExists=/sysroot/var/lib/pgsql
ConditionPathExists=!/var/lib/pgsql/.migration-complete

[Service]
Type=oneshot
RemainAfterExit=yes
# rsync preserves ownership, permissions, xattrs, hardlinks
ExecStart=/usr/bin/rsync -aHAX /sysroot/var/lib/pgsql/ /var/lib/pgsql/
ExecStart=/usr/bin/touch /var/lib/pgsql/.migration-complete
ExecStart=/usr/bin/systemctl disable bootc-migration-data.service

[Install]
WantedBy=multi-user.target
```

The service disables itself after running successfully so it does not fire again on
subsequent boots.

**Pros:**
- After migration, the new bootc system is self-contained — no dependency on `/sysroot`
- The old root can be cleaned up after verification
- The image is still usable on a fresh machine (the service finds no `/sysroot` and skips)
- Works with `zstd:chunked` image deduplication and normal `bootc upgrade`

**Cons:**
- First boot takes longer (rsync of potentially large data directories)
- Requires enough free disk space to hold both the old and new copy simultaneously
- If the first-boot service fails mid-copy, the system may be in a partially migrated state
- File ownership and SELinux labels must be correct after the copy

**Best for:** Systems where long-term self-containment matters and disk space permits a
temporary second copy.

---

### Strategy C: Filesystem-level snapshot / reflink copy

**Idea:** On filesystems that support it (btrfs, XFS with reflinks enabled), use `cp
--reflink=always` instead of `rsync`. A reflink copy is instantaneous and uses no extra
disk space until the data diverges — it is effectively a copy-on-write snapshot of the
data.

```bash
# In the first-boot migration service:
cp -a --reflink=always /sysroot/var/lib/pgsql/ /var/lib/pgsql/
```

On btrfs, this can also be implemented as a subvolume snapshot:

```bash
btrfs subvolume snapshot /sysroot/var/lib/pgsql /var/lib/pgsql
```

**Pros:**
- Instantaneous — first boot is not slow even for large databases
- No extra disk space consumed at migration time (copy-on-write)
- After migration, the new system is self-contained

**Cons:**
- Only works on btrfs or XFS with reflinks; ext4 is not supported
- Requires the source and destination to be on the same filesystem (same btrfs pool or XFS
  volume)
- `bootc install to-existing-root` typically puts `/var` on the same physical disk as the
  old root, so this is often satisfied — but not guaranteed on complex storage layouts

**Best for:** btrfs-rooted systems (Fedora default) where the reflink constraint is met.

---

### Strategy D: `/var` re-use via ostree `--sysroot` layout

**Idea:** Instead of migrating data, configure the new bootc deployment to use the existing
`/var` directly, rather than creating a new empty `/var`. This is closer to how
`from-existing-root` handles it — the old `/var` stays at the physical root and the bootc
system's `/var` is bind-mounted from there.

In the ostree model, `/var` is explicitly not part of the immutable image content. It lives
at `$sysroot/var` and is bind-mounted to `/var` in the booted deployment. If the sysroot is
the same physical root as the old package-mode system, the old `/var` is already there and
ostree will mount it automatically.

`bootc install to-existing-root` already preserves the old `/var` on the physical disk.
The question is whether the new bootc deployment's `/var` is the same directory or a new
empty one.

Looking at bootc's install code: after `to-existing-root`, the ostree sysroot is at `/`
(the physical root), and ostree bind-mounts `$sysroot/var` → `/var`. Since the old
`/var` is at `$sysroot/var` (i.e., `/var` on the physical disk, untouched by the
install), **the old `/var` data should already be accessible at `/var` in the new system
after reboot** — provided the bootc image's services expect data at the same paths.

This is actually the default behaviour of `to-existing-root`. The problem is that operators
do not always realise this, and the inspectah-generated Containerfile (which `dnf install`s
packages fresh) will result in RPM `%post` scriptlets initialising empty data directories
that shadow or conflict with the existing data.

**Practical implication:** The Containerfile must be careful not to run service-initialisation
commands (e.g., `postgresql-setup --initdb`) that would overwrite existing data in `/var`.
These init steps should be guarded with `ConditionPathExists=!/var/lib/pgsql/PG_VERSION`
in the service unit, which RPM packages often already do correctly.

**Pros:**
- No copying at all — the simplest possible approach
- No first-boot delay
- No extra disk space required

**Cons:**
- Relies on understanding that `to-existing-root` preserves `/var` — easy to get wrong
- RPM `%post` init scripts in the Containerfile may corrupt existing data if not guarded
- The image is not usable on a fresh machine without separate data provisioning
- Does not handle data that was in `/home`, `/opt`, or other non-`/var` locations

**Best for:** Operators who understand the ostree storage model and want zero migration
overhead, accepting that the image is host-tied.

---

### Strategy E: LVM snapshot before conversion (rollback safety net)

This is not a state-migration strategy but a prerequisite that makes all of the above safer.

Before running `bootc install to-existing-root`, take an LVM snapshot of the root logical
volume:

```bash
lvcreate -L 10G -s -n root-premigration /dev/vg0/root
```

If anything goes wrong during migration or on first boot:

```bash
# Boot from rescue media
lvconvert --merge /dev/vg0/root-premigration
reboot  # boots back into the package-mode snapshot
```

The snapshot can be removed after the operator has verified the new system is working
correctly. This is orthogonal to which state-migration strategy is used and is strongly
recommended as a safety net for production systems.

---

## What inspectah Would Need to Generate

For the hybrid workflow to be practical, inspectah would need a migration mode that generates
additional artifacts alongside the Containerfile:

1. **State inventory** — a list of directories in `/var` (and `/opt`, `/home`, etc.) that
   contain data that will need to be migrated. This can be derived from the services
   inspector (what services are enabled and what data dirs they use) and the storage
   inspector (what mounts exist).

2. **Migration service unit(s)** — for Strategy A or B (both rejected): generated `.mount`
   or `.service` files were considered but ruled out (see above). The viable path is
   Strategy C or D.

3. **Containerfile guards** — `RUN` instructions in the Containerfile that skip
   initialisation steps if the existing data directory already exists (Strategy D).

4. **Migration report** — a section of the audit report that lists each piece of mutable
   state, which strategy is recommended for it, and what the operator must do manually.

---

## Recommended Approach per Data Category

| Data Category | Recommended Strategy | Notes |
|---|---|---|
| PostgreSQL / MySQL data in `/var/lib/` | D (re-use) or C (reflink) | Re-use works if `%post` scripts are guarded; reflink if on btrfs/XFS |
| User home dirs in `/home` | D (re-use, via `/var/home` symlink) | bootc converts `/home` → `var/home`; old `/var/home` is used |
| `/opt` third-party software | Image (bake into Containerfile) | Non-RPM stubs in Containerfile need manual staging; ~~A~~ bind-mount rejected |
| `/etc` config | Image (Containerfile `COPY`) | inspectah already handles this |
| Log files in `/var/log` | Don't migrate | Logs are ephemeral; start fresh |
| Kerberos keytabs | Manual re-enroll | Host-specific; cannot be baked into image; ~~A~~ bind-mount rejected |
| TLS certificates in `/etc/pki` | Image (if non-secret) or manual | inspectah redacts; operator must re-inject secrets |
| `/var/lib/containers` (podman storage) | Don't migrate | Quadlets in the new image will pull fresh |
| `/var/spool/cron` (per-user crontabs) | inspectah captures system cron; user crontabs need manual migration | |
| RHEL subscription certs | inspectah `--preserve subscription` | Already handled |

---

## Open Design Questions

These are the decisions that need to be made before this workflow can be implemented:

1. **Who generates the migration service units — inspectah or a separate tool?**
   inspectah already has the service and storage inspector data to know what needs migrating.
   A `--migration` flag on `inspectah scan` is the most natural integration point.

2. **Should `bootc install to-existing-root` grow a `--preserve-var` or `--migrate-data`
   flag?** The current behaviour (leaving `/var` in place on the physical root and having
   ostree bind-mount it) is already close to Strategy D. Making this behaviour explicit and
   documented would help operators rely on it intentionally rather than accidentally.

3. ~~**How should the first-boot migration service (Strategy B) handle failures?**~~ Moot —
   Strategy B was rejected precisely because atomic failure handling is not achievable with
   a first-boot rsync.

4. **What is the right scope for "bake into the image" vs "migrate at runtime"?** The
   Containerfile is the right place for software and config; `/var` data is the right place
   for runtime state. The line is clear in principle but blurry in practice (e.g., a TLS
   cert manually dropped into `/etc/pki` by an operator is config, but it is also a secret
   that cannot be in a shared image).

5. ~~**Can `bootc install to-existing-root` be extended to run a pre-reboot migration hook?**~~
   This was motivated by Strategy B (pre-reboot rsync). Since B is rejected, the hook is
   not needed — Strategy D requires no hook, and Strategy C runs instantaneously via reflink
   and does not need a careful failure window.

6. **How does the hybrid approach interact with the fleet use case?** If inspectah generates
   a single base image for many machines (its primary value), the migration service units
   must be machine-specific and not baked into the image itself. They should be injected
   into the ostree deployment directory before first boot, not into the image layers. This
   is similar to how `--root-ssh-authorized-keys` works today.
