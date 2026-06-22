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

### Strategy C: Filesystem-level reflink copy (btrfs / XFS only)

**Idea:** On filesystems that support it (btrfs, XFS with reflinks enabled), use `cp
--reflink=always` or a btrfs subvolume snapshot to move data from `/sysroot/var/...` into
the new deployment's `/var/...`. A reflink copy is instantaneous and uses no extra disk
space until the data diverges — it is a copy-on-write snapshot, not a byte-for-byte copy,
so it avoids the failure-mode and space problems of Strategy B.

This must happen before the first reboot, while the old root is still live and the new
deployment directory has been written by `bootc install to-existing-root` but the system
has not yet booted into it.

```bash
# After `bootc install to-existing-root` completes, before rebooting:

# Find the new deployment's var directory
NEW_VAR=$(ostree admin --sysroot=/target --print-current-dir | sed 's|deploy/[^/]*$|var|')

# Reflink-copy the data (instantaneous on btrfs/XFS, no extra space)
cp -a --reflink=always /var/lib/pgsql/  "${NEW_VAR}/lib/pgsql/"
cp -a --reflink=always /var/lib/redis/  "${NEW_VAR}/lib/redis/"

# On btrfs, alternatively use a subvolume snapshot:
# btrfs subvolume snapshot /var/lib/pgsql "${NEW_VAR}/lib/pgsql"
```

Because this runs before reboot (in the still-running package-mode system), there is no
ambiguity about which `/var` is which and no risk of a partially migrated system trying to
serve traffic.

**Pros:**
- Instantaneous — no first-boot delay even for multi-GB databases
- No extra disk space consumed at migration time (copy-on-write)
- Runs pre-reboot in a known-good environment, not mid-boot in an uncertain state
- After reboot, the new system is fully self-contained

**Cons:**
- Only works on btrfs or XFS with reflinks; ext4 is not supported — use as an optional
  fast path, not the default
- Source and destination must be on the same filesystem (same btrfs pool or XFS volume)

**Best for:** btrfs-rooted systems (Fedora default) as an optional accelerated path.
Fall back to a post-reboot manual `rsync` from `/sysroot/var/...` for ext4 systems.

---

### Strategy D: Explicit `/var` wiring via `systemd.mount-extra` kernel argument

**Important correction from the original version of this document:** The earlier description
of Strategy D claimed that the old package-mode `/var` was automatically used by the new
bootc deployment. **This is wrong.** After `bootc install to-existing-root`:

- The old `/var` remains at the physical root, accessible post-reboot at `/sysroot/var`
- The new bootc system's `/var` is bind-mounted from
  `/sysroot/ostree/deploy/default/var/` — a **new, initially-empty directory** — not from
  `/sysroot/var`
- The old data at `/sysroot/var` is stranded and inaccessible to applications unless
  something explicitly wires it in

The cleanest explicit mechanism is the `systemd.mount-extra` kernel argument, which bootc
passes through to the deployed system's kernel command line:

```bash
bootc install to-existing-root \
    --karg "systemd.mount-extra=UUID=<uuid-of-var-partition>:/var:xfs:defaults"
```

This works when `/var` is a **separate partition** (its own UUID) or a btrfs subvolume
(using `subvol=` in the mount options). systemd then mounts that partition at `/var`
instead of using the ostree stateroot's empty `var/` directory, giving the new system
direct access to all the original application data.

If `/var` is not a separate partition but is on the same filesystem as `/` (common on
simple single-disk installs), an alternative is to inject a `var.mount` unit directly into
the deployment directory before rebooting:

```bash
DEPLOY_ETC=$(ostree admin --sysroot=/target --print-current-dir)/etc
mkdir -p "${DEPLOY_ETC}/systemd/system"

cat > "${DEPLOY_ETC}/systemd/system/var.mount" << 'EOF'
[Unit]
Description=Bind-mount old /var into new bootc deployment
Before=local-fs.target

[Mount]
What=/sysroot/var
Where=/var
Type=none
Options=bind

[Install]
WantedBy=local-fs.target
EOF

systemctl --root="${DEPLOY_ETC}/.." enable var.mount
```

Note that the bind-mount form (pointing at `/sysroot/var`) still creates a dependency on
the old root not being cleaned up — but it is explicit, auditable, and can be replaced
once the data has been physically migrated or the image is rebuilt to include the mount
permanently.

**`/etc` is a separate problem from `/var` and is not solved here** — see the `/etc`
section below.

**Pros:**
- Explicit and auditable — the operator knows exactly what is happening
- No data copying at all when `/var` is a separate partition
- The deployment directory is fully writable before first boot, making pre-reboot injection
  straightforward
- Well-documented in the bootc install docs

**Cons:**
- Requires `/var` to be a separate partition (or btrfs subvolume) for the cleanest form
- The bind-mount form still ties the new system to `/sysroot/var` being present
- Does not help with `/etc` (see below) or data outside `/var`

**Best for:** Systems where `/var` is already a separate partition or btrfs subvolume,
which is the recommended layout for any production bootc migration target.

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

## The `/etc` Problem

`/var` and `/etc` require different treatment and are often conflated.

### What bootc does with `/etc` at install time

At install time (`bootc install to-existing-root`), the new deployment's `/etc` is
populated **directly from the image**. The 3-way merge that bootc is known for only fires
during **upgrades** (`bootc upgrade`). At upgrade time the three inputs are:

- **A (pristine)** — the previous image's `/usr/etc` (what the old image shipped as its
  defaults, stored by ostree inside the commit)
- **B (current live)** — the running deployment's `/etc`, which may have been locally
  modified by an admin
- **C (new image)** — the new image's `/etc`

The algorithm computes A→B to find what the admin changed, then applies those changes on
top of C. At install time there is no previous deployment, so `merge_deployment` is `None`
and the merge is skipped entirely. The image's `/etc` wins unconditionally.

### Could the 3-way merge run during `bootc install` instead?

Yes — this is architecturally feasible and the inputs are all available in the right place
at the right time. The mapping would be:

- **A (pristine baseline)** → the container image's own `/usr/etc` (what the packages
  install by default, readable from the newly-written deployment at
  `${DEPLOY_PATH}/usr/etc/` before reboot)
- **B (current live)** → the running machine's `/etc`, accessible at `/target/etc` during
  `install to-existing-root`
- **C (new image)** → the new deployment's `/etc/` as written by ostree into
  `${DEPLOY_PATH}/etc/`

bootc already performs post-deploy writes to the deployment's `etc/` before reboot — it
writes `etc/fstab` (install.rs:1228) and injects SSH authorized keys (install.rs:1236).
The deployment directory is fully mutable at that point. Inserting a 3-way merge call
there is a natural extension of existing code.

The `bootc-etc-merge` crate (`crates/etc-merge/src/lib.rs`) accepts arbitrary directory
handles as its inputs — it has no hardcoded assumption about where A, B, and C come from.
Wiring in the running machine's `/etc` as B and the image's `/usr/etc` as A is a matter
of opening the right file descriptors and calling the existing merge pipeline.

**One important nuance:** the running machine's `/etc` will differ from the new image's
`/usr/etc` in many ways because they come from completely different OS installs, not from a
previous version of the same image. The diff A→B will therefore be large — essentially the
entirety of the machine's `/etc` customisations will look like "local modifications." That
is the correct behaviour for a migration: you want everything the admin changed to survive.
The risk is that truly machine-specific files (SSH host keys, machine-id, hostname) would
also be pulled in, just as they would be with a naive `cp`. The operator would still need
to scrub those, but the merge provides a principled framework for doing so compared to
copying `/etc` wholesale.

**This does not exist today.** There is no `--merge-etc` flag on `bootc install`.
The bootc docs explicitly say: *"Any data from `/etc` that you want to use in the new
system must be manually copied from `/sysroot/etc` to `/etc` after rebooting."*
This would be a meaningful upstream contribution.

### What `bootc install from-existing-root` does with `/etc`

`from-existing-root` takes a different path: it snapshots the entire running filesystem
including `/etc` verbatim into the OCI image. The running `/etc` — admin modifications and
all — becomes the image's `/etc`. There is no merge, no separation of defaults vs.
modifications.

This has an interesting property for future upgrades: because the image's `/usr/etc`
(ostree's pristine baseline) and the initial live `/etc` are identical (both came from the
same snapshot), the 3-way merge on the *first upgrade* sees zero A→B diff. It treats all
of the machine's `/etc` as "unmodified relative to the image defaults" and applies the new
image's changes cleanly. This is correct behaviour — it is the right starting point for a
migration snapshot.

The downside is that the resulting image is inherently machine-specific. SSH host keys,
machine-id, and hostname are all baked in. Using it as a fleet base image would deploy
those host-specific identities to every machine.

### What inspectah does (and does not) handle

inspectah takes the middle path: its config inspector walks `/etc`, diffs each file against
the base image default, and generates `COPY` instructions only for files that differ. The
Containerfile's `/etc` already contains the operator's customisations at build time. For
the hybrid workflow, the `/etc` problem is largely handled at the image build stage.

The gaps:

- **Host-specific files** — SSH host keys, machine-id, hostname, DHCP leases. These should
  be removed from the inspectah `COPY` tree before building. inspectah flags many but not
  all.
- **Redacted secrets** — API keys, database passwords, LDAP bind credentials. These appear
  in `secrets-review.md` and must be re-injected by another mechanism.
- **Files inspectah missed** — anything whose content inspectah did not correctly identify
  as differing from the base image default.

### Pre-reboot `/etc` injection for anything the image cannot carry

For host-specific files and secrets, the deployment-directory injection pattern works: the
deployment's `etc/` is fully writable after `bootc install to-existing-root` completes but
before the system reboots.

```bash
DEPLOY_ETC=$(ostree admin --sysroot=/target --print-current-dir)/etc

# NetworkManager profiles — host-specific, cannot be in a fleet image
cp -a /etc/NetworkManager/system-connections/ \
      "${DEPLOY_ETC}/NetworkManager/system-connections/"

# SSH host keys — machine identity
cp /etc/ssh/ssh_host_*_key     "${DEPLOY_ETC}/ssh/"
cp /etc/ssh/ssh_host_*_key.pub "${DEPLOY_ETC}/ssh/"
```

bootc's `--root-ssh-authorized-keys` flag is the official supported version of this
pattern for SSH authorized keys. A future `--merge-etc` flag on `bootc install` would
be the principled generalisation of this to the full `/etc`.

---

## A Note on composefs

composefs is an experimental bootc storage backend (alternative to the default ostree
backend) based on EROFS + content-addressed objects with fs-verity integrity checking. It
enables a sealed, verifiable root filesystem whose hash can be embedded in a UKI and
covered by Secure Boot.

It does **not** change the `/var` or `/etc` semantics in any way relevant to migration:

- Both the ostree backend and the composefs backend bind-mount `/var` from the stateroot's
  deployment `var/` directory — not from the physical root's `/var`. The old package-mode
  `/var` is stranded at `/sysroot/var` regardless of which backend is used.
- Both backends populate the deployment's `/etc` from the image at install time. The 3-way
  merge on upgrade works identically in both.
- composefs does add `etc.transient` and `root.transient` options, which make `/etc`
  discarded on each reboot. This is the opposite of what migration needs.

The value of composefs for migration is indirect: a composefs-backed image is more
efficiently stored (content-addressed deduplication) and can be integrity-verified. If
the organisation is deploying a fleet of machines from a single inspectah-generated base
image, composefs deduplication reduces registry storage and network transfer costs. But it
does not simplify the state migration problem.

---

## What inspectah Would Need to Generate

For the hybrid workflow to be practical, inspectah would need a migration mode that generates
additional artifacts alongside the Containerfile:

1. **State inventory** — a list of directories in `/var` (and `/opt`, `/home`, etc.) that
   contain data that will need to be migrated. This can be derived from the services
   inspector (what services are enabled and what data dirs they use) and the storage
   inspector (what mounts exist).

2. **Migration script** — a shell script to run after `bootc install to-existing-root`
   completes but before rebooting. For btrfs/XFS systems it uses `--reflink=always` (Strategy C);
   for others it documents what must be manually handled post-reboot from `/sysroot/var`.

3. **Pre-reboot injection script** — for secrets and host-specific `/etc` files that cannot
   be in the image, a script that copies them into the deployment directory before reboot
   (the deployment-directory injection pattern from the `/etc` section above).

4. **Migration report** — a section of the audit report that lists each piece of mutable
   state, which strategy applies, and what the operator must verify manually.

---

## Recommended Approach per Data Category

| Data Category | Recommended Strategy | Notes |
|---|---|---|
| PostgreSQL / MySQL data in `/var/lib/` | C (reflink, btrfs/XFS) or D (`systemd.mount-extra` with separate `/var` partition) | Cleanest when `/var` is a separate partition; reflink otherwise |
| User home dirs in `/home` | D (`systemd.mount-extra`) or reflink copy | bootc converts `/home` → `var/home`; old `/var/home` needs explicit wiring |
| `/opt` third-party software | Image (bake into Containerfile) | Non-RPM stubs in Containerfile need manual staging |
| `/etc` config | Image (Containerfile `COPY` via inspectah) | inspectah handles this; scrub host-specific files before building |
| Host-specific `/etc` (NIC profiles, SSH host keys) | Pre-reboot deployment-dir injection | Cannot be in a fleet image; inject explicitly before reboot |
| Secrets in `/etc` (passwords, API keys) | Pre-reboot injection or external secrets manager | inspectah redacts these; must be re-injected out-of-band |
| Log files in `/var/log` | Don't migrate | Logs are ephemeral; start fresh |
| Kerberos keytabs | Manual re-enroll | Host-specific; must be re-issued for the new system identity |
| TLS certificates in `/etc/pki` | Image (if non-secret) or pre-reboot injection | inspectah redacts private keys |
| `/var/lib/containers` (podman storage) | Don't migrate | Quadlets in the new image will pull fresh |
| Per-user crontabs in `/var/spool/cron` | Manual | inspectah captures system cron; user crontabs need manual migration |
| RHEL subscription certs | inspectah `--preserve subscription` | Already handled |

---

## Open Design Questions

These are the decisions that need to be made before this workflow can be implemented:

1. **Who generates the migration script — inspectah or a separate tool?**
   inspectah already has the service and storage inspector data to know what needs migrating.
   A `--migration` flag on `inspectah scan` is the most natural integration point, producing
   a `migrate.sh` script alongside the Containerfile.

2. **Should `bootc install to-existing-root` grow first-class support for `/var` wiring?**
   The `--karg systemd.mount-extra=...` approach works but is manual and error-prone. A
   `--preserve-var-partition UUID=<uuid>` flag that wires in the old `/var` partition
   automatically would be much more operator-friendly.

3. ~~**How should the first-boot migration service (Strategy B) handle failures?**~~ Moot —
   Strategy B was rejected precisely because atomic failure handling is not achievable with
   a first-boot rsync.

4. **Should `bootc install` grow a `--merge-etc` flag?** The 3-way merge infrastructure
   already exists in the `bootc-etc-merge` crate and the deployment directory is writable
   after `deploy_tree_with_options` returns (install.rs:1228 already writes `etc/fstab`
   there). Wiring in the running machine's `/etc` as the "current live" input and the
   image's `/usr/etc` as the "pristine" input would give a principled, automated `/etc`
   migration path — better than either wholesale copying or relying solely on inspectah's
   `COPY` instructions. This would be a meaningful upstream bootc contribution.

5. ~~**Can `bootc install to-existing-root` be extended to run a pre-reboot migration hook?**~~
   This was motivated by Strategy B (pre-reboot rsync). Since B is rejected, this is moot
   for data migration. The deployment-directory injection pattern covers `/etc` pre-reboot
   injection without needing a hook.

6. **How does the hybrid approach interact with the fleet use case?** If inspectah generates
   a single base image for many machines (its primary value), the migration script and
   pre-reboot injection scripts must be machine-specific and run on each host individually.
   The image itself stays generic; only the migration artifacts are host-specific.
