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
derived from a bootc base, then pass that image to a **modified `bootc install
from-existing-root`** that installs it onto the running host while preserving the running
system's mutable state — `/var` data and `/etc` modifications — rather than generating a
new image from a filesystem snapshot.

This requires a **foundational change to `from-existing-root`**: instead of snapshotting
the running filesystem into an OCI image, it accepts a pre-built image as an argument and
focuses entirely on the state-preservation problem. The image-building responsibility moves
to inspectah; `from-existing-root` becomes the installation and migration orchestrator.

The result is a system that:
- Boots from a proper `FROM <bootc-base>` derived image with a real Containerfile and a
  real upgrade path
- Retains all application data, user home directories, and `/etc` customisations from the
  original package-mode system
- Has a clear answer to "how do I upgrade this to the next OS version?"

---

## Proposed New Interface

Today `from-existing-root` takes no image argument — it builds one from the running system.
Under this proposal it would take the pre-built image as a required argument:

```bash
# Today (current behaviour — snapshot + install):
bootc install from-existing-root --image-ref registry.example.com/myorg/myhost:v1

# Proposed (install supplied image + preserve state):
bootc install from-existing-root --image registry.example.com/myorg/myhost:v1
```

The `--image-ref` argument on the current command is the registry reference the snapshot
gets pushed to. The new `--image` argument is the pre-built inspectah image to install.
These are semantically distinct and warrant different flag names.

---

## High-Level Workflow

```
Step 1: Run inspectah on the package-mode host
         → generates Containerfile + config tree

Step 2: Review and edit the Containerfile
         → resolve FIXME stubs, scrub host-specific files

Step 3: Build and push the image to a registry

Step 4: Run the modified bootc install from-existing-root --image <registry-ref>
         → installs the inspectah-built image via bootc install to-existing-root
         → preserves /var (application data, home dirs)
         → merges /etc (running system's modifications applied to the new image's /etc)

Step 5: Reboot into the new bootc system

Step 6: Verify, then optionally clean up old root content
```

The key difference from both prior approaches: `from-existing-root` is no longer building
an image. It is installing a known-good, pre-reviewed image and taking care of the
state-preservation work that plain `bootc install to-existing-root` leaves to the operator.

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
(the physical root, now behind the ostree overlay). Applications in the new bootc image
start fresh with empty `/var` and cannot find their data. The modified `from-existing-root`
solves this inside the command itself.

---

## State Preservation: `/var`

### The problem

After `bootc install to-existing-root`:

- The old `/var` remains on the physical disk, accessible at `/sysroot/var`
- The new bootc system's `/var` is bind-mounted from
  `/sysroot/ostree/deploy/default/var/` — a **new, initially-empty directory**
- The old data at `/sysroot/var` is stranded and invisible to applications

The modified `from-existing-root` must wire the old `/var` into the new deployment before
the first reboot, while still running in the package-mode environment where the paths are
unambiguous.

### Strategy C: Reflink copy (btrfs / XFS) — preferred where available

On filesystems that support it (btrfs, XFS with reflinks enabled), `from-existing-root`
uses `cp --reflink=always` to populate the new deployment's `var/` directory from the
running system's `/var`. A reflink copy is instantaneous and uses no extra disk space until
data diverges — it is copy-on-write, not a byte-for-byte copy.

```bash
# Conceptual implementation inside the modified from-existing-root,
# after bootc install to-existing-root has written the deployment:

NEW_VAR=$(ostree admin --sysroot=/target --print-current-dir | sed 's|deploy/[^/]*$|var|')

cp -a --reflink=always /var/lib/pgsql/  "${NEW_VAR}/lib/pgsql/"
cp -a --reflink=always /var/lib/redis/  "${NEW_VAR}/lib/redis/"
# ... for each data directory identified by inspectah's state inventory
```

Because this runs pre-reboot in the still-running package-mode environment, there is no
ambiguity about which `/var` is which and no risk of a partially-migrated system trying to
serve traffic.

**Pros:**
- Instantaneous — no delay even for multi-GB databases
- No extra disk space consumed at migration time
- After reboot, the new system is fully self-contained; `/sysroot` can be cleaned up

**Cons:**
- Only works on btrfs or XFS with reflinks; not available on ext4

### ~~Strategy A: Bind-mount inheritance via `systemd.mount` units~~ (rejected)

> **Rejected:** Keeping permanent `.mount` units pointing at `/sysroot/var/...` is not
> sustainable. It prevents ever running `bootc-destructive-cleanup`, ties the system to the
> physical layout of the pre-migration root indefinitely, and means the system can never be
> cleanly re-deployed from the image alone.

**Idea:** Generate systemd `.mount` units that bind-mount subdirectories of
`/sysroot/var/...` into the new deployment's `/var`.

```ini
[Mount]
What=/sysroot/var/lib/pgsql
Where=/var/lib/pgsql
Type=none
Options=bind
```

**Pros:** No data copying; works immediately on first boot; reversible.

**Cons:** The old root at `/sysroot` must never be cleaned up; the `/sysroot` dependency is
permanent; the image is no longer self-contained or re-deployable.

### ~~Strategy B: Physical rsync on first boot~~ (rejected)

> **Rejected:** A first-boot rsync is not atomic. If interrupted mid-copy the system is
> left with data split across `/sysroot/var` and `/var` — difficult to reason about and
> potentially corrupted from the application's perspective. File ownership and SELinux
> labels cannot be guaranteed correct after a blind cross-filesystem copy.

**Idea:** A first-boot service that rsyncs data from `/sysroot/var/...` into `/var/...`.

**Cons:** Non-atomic; partial failure leaves state unclear; SELinux label and ownership
hazards; requires 2× disk space.

### Strategy D: Explicit `/var` wiring via `systemd.mount-extra` (fallback for ext4)

On ext4 systems where reflinks are unavailable, `from-existing-root` falls back to wiring
in the old `/var` via the `systemd.mount-extra` kernel argument or a pre-reboot mount unit
injection. This creates a temporary dependency on `/sysroot/var` but is explicit and
auditable.

When `/var` is already a **separate partition** (its own UUID), the cleanest form uses the
kernel argument:

```bash
bootc install to-existing-root \
    --karg "systemd.mount-extra=UUID=<uuid-of-var-partition>:/var:xfs:defaults"
```

When `/var` shares the physical root filesystem, a `var.mount` unit is injected into the
deployment directory before reboot:

```bash
DEPLOY_ETC=$(ostree admin --sysroot=/target --print-current-dir)/etc

cat > "${DEPLOY_ETC}/systemd/system/var.mount" << 'EOF'
[Unit]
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

This is a transitional state: the operator can later reflink-copy the data (if they migrate
to btrfs) or rsync it post-reboot from the now-quiesced `/sysroot/var`, then remove the
mount unit and clean up `/sysroot`.

### Strategy E: LVM snapshot (rollback safety net, orthogonal to the above)

Before running `from-existing-root` on a production system, take an LVM snapshot of the
root volume:

```bash
lvcreate -L 10G -s -n root-premigration /dev/vg0/root
```

If migration fails or the new system misbehaves, boot from rescue media and merge the
snapshot back. This is not a state-migration strategy — it is a prerequisite for safe
migration on production systems regardless of which `/var` strategy is used.

---

## State Preservation: `/etc`

### The problem

Plain `bootc install to-existing-root` populates the new deployment's `/etc` directly from
the image. The 3-way merge that bootc uses during upgrades does not fire at install time
because there is no prior deployment to diff against. The running machine's `/etc`
customisations — NIC profiles, sshd config, custom CA certs, etc. — end up at
`/sysroot/etc` but are not in the active `/etc` of the new system.

### The solution: run the 3-way merge at install time

The 3-way merge is architecturally feasible at install time. The three inputs exist and are
accessible before the first reboot:

| Merge input | Source at install time |
|---|---|
| **A — pristine baseline** | The new image's `/usr/etc` (the packages' shipped defaults), at `${DEPLOY_PATH}/usr/etc/` |
| **B — current live** | The running machine's `/etc`, at `/etc` (or `/target/etc` from inside the install container) |
| **C — new image** | The new deployment's `/etc/`, at `${DEPLOY_PATH}/etc/` |

The algorithm computes A→B to find what the admin changed relative to the image defaults,
then applies those changes on top of C. For a migration, the diff A→B will be large —
essentially everything the admin ever customised — which is correct: you want it all to
survive. The risk is that machine-specific files (SSH host keys, machine-id, hostname)
are also included in that diff, but the merge provides a principled framework for filtering
them rather than requiring a wholesale `/etc` copy.

The `bootc-etc-merge` crate (`crates/etc-merge/src/lib.rs`) accepts arbitrary directory
handles and has no hardcoded assumption about where A, B, and C come from. bootc already
performs post-deploy writes to the deployment's `etc/` (writing `etc/fstab` at
install.rs:1228, injecting SSH keys at install.rs:1236). Inserting the merge call there is
a natural extension.

**This does not exist today.** There is no `--merge-etc` flag on `bootc install`. The docs
explicitly say manual copying is required. Adding it — specifically as part of the modified
`from-existing-root` that takes a pre-built image — is the clean upstream contribution that
makes this workflow practical.

### What inspectah already handles

inspectah's config inspector diffs `/etc` against the base image default and generates
`COPY` instructions for every file that differs. The Containerfile's `/etc` already carries
the operator's customisations at build time. For much of `/etc` this is already solved by
the time the image is built.

The gaps that the install-time merge must still cover:

- **Host-specific files scrubbed from the image** — SSH host keys, machine-id, hostname,
  DHCP leases, NIC profiles. These are intentionally excluded from the fleet image but must
  be present on the specific machine being migrated.
- **Redacted secrets** — API keys, database passwords, LDAP bind credentials. inspectah
  redacts these; they must come from the running `/etc` at install time.
- **Files inspectah missed** — anything not correctly identified as differing from the base
  image default.

For the modified `from-existing-root`, the merge handles all three categories automatically
because it reads the full running `/etc` as input B.

### Interaction with the existing `from-existing-root` snapshot approach

The current `from-existing-root` bakes the entire running `/etc` verbatim into the OCI
image. This has an interesting side effect: on the first upgrade, the 3-way merge sees zero
A→B diff (the pristine and live `/etc` started identical), so the new image's changes apply
cleanly. But the image is inherently machine-specific — SSH host keys, machine-id, and
hostname are baked in — making it unsuitable as a fleet base.

The modified `from-existing-root` avoids this: the image is generic (built by inspectah
without host-specific material), and the host-specific state is applied at install time via
the 3-way merge. Future upgrades then use the normal upgrade-time merge, with a clean
A→B baseline to diff against.

---

## A Note on composefs

composefs is an experimental bootc storage backend based on EROFS + content-addressed
objects with fs-verity integrity checking. It does **not** change the `/var` or `/etc`
semantics in any way relevant to migration:

- Both the ostree and composefs backends bind-mount `/var` from the stateroot's deployment
  `var/` directory — not from the physical root's `/var`. The old `/var` is stranded at
  `/sysroot/var` regardless of backend.
- Both backends populate the deployment's `/etc` from the image at install time. The 3-way
  merge on upgrade works identically in both.
- composefs adds `etc.transient` and `root.transient` options that make `/etc` ephemeral on
  each reboot — the opposite of what migration needs.

The value of composefs for migration is indirect: a composefs-backed image is more
efficiently stored (content-addressed deduplication). If inspectah generates a single base
image for a fleet, composefs reduces registry storage and network transfer costs. It does
not simplify the state migration problem itself.

---

## Required Changes to `from-existing-root`

The modified `from-existing-root` is a significant departure from the current
implementation. The changes in scope:

| Capability | Current `from-existing-root` | Modified `from-existing-root` |
|---|---|---|
| Image source | Generates from running filesystem snapshot | Accepts pre-built image as `--image` argument |
| Image build step | `buildah from scratch` + `tar` + `buildah add` | Removed entirely |
| `/etc` handling | Snapshotted verbatim into image | 3-way merge of running `/etc` into deployment at install time |
| `/var` handling | Snapshotted verbatim into image | Reflink copy (btrfs/XFS) or `systemd.mount-extra` wiring (ext4 fallback) |
| State inventory | None (takes everything) | Reads inspectah state inventory to know which `/var` dirs to migrate |
| Registry push | Required (pushes snapshot image) | Required (pushes pre-built image; or `--skip-push` for local) |
| Result | Machine-specific black-box image | Generic fleet image + machine-specific state preserved on disk |

The install pipeline itself (`bootc install to-existing-root`) is unchanged. The
modifications are in the pre- and post-install orchestration that `from-existing-root`
wraps around it.

---

## What inspectah Would Need to Generate

For the modified `from-existing-root` to know what to migrate, inspectah needs to produce
a machine-readable state inventory alongside the Containerfile:

1. **State inventory** (`migration-state.json`) — lists each `/var` directory containing
   data that must be migrated, derived from the services inspector (what services are enabled
   and their data dirs) and storage inspector (what mounts exist). `from-existing-root` reads
   this to drive the reflink copy or mount wiring.

2. **Migration report** (`migration-report.md`) — human-readable summary of what will be
   migrated automatically vs. what requires manual intervention (non-RPM software in `/opt`,
   per-user crontabs, Kerberos keytabs, etc.).

---

## Recommended Approach per Data Category

| Data Category | How it is handled |
|---|---|
| PostgreSQL / MySQL data in `/var/lib/` | Reflink copy (btrfs/XFS) or `systemd.mount-extra` wiring (ext4), driven by state inventory |
| User home dirs | Reflink copy of `/var/home` into new deployment `var/` |
| `/etc` config (non-secret, non-host-specific) | inspectah `COPY` in the Containerfile; already in the image |
| Host-specific `/etc` (NIC profiles, SSH host keys) | Install-time 3-way merge reads from running `/etc` |
| Secrets in `/etc` (passwords, API keys) | Install-time 3-way merge reads from running `/etc` |
| Log files in `/var/log` | Not migrated — ephemeral |
| `/opt` third-party software | Manual — inspectah provides advisory stubs in Containerfile |
| Kerberos keytabs | Manual re-enroll — host-specific identity |
| `/var/lib/containers` (podman storage) | Not migrated — quadlets pull fresh |
| Per-user crontabs in `/var/spool/cron` | Manual — inspectah captures system cron only |
| RHEL subscription certs | inspectah `--preserve subscription`; already in image |

---

## Open Design Questions

1. **How does `from-existing-root` know which `/var` directories to migrate?**
   It needs the inspectah `migration-state.json` inventory. Should `from-existing-root`
   accept it as a flag (`--migration-state inspectah-output.tar.gz`), or should it perform
   its own independent scan of running services? The former keeps the tools loosely coupled;
   the latter makes `from-existing-root` usable without inspectah.

2. **Should `from-existing-root` fall back to migrating all of `/var` when no inventory is
   provided?** A conservative default would be to reflink-copy the entirety of `/var` into
   the new deployment's `var/` — this is safe (same data, same filesystem) and avoids the
   need to know which specific directories are application data vs. ephemeral content.
   The downside is that log files and caches also get copied, wasting space.

3. **Should the `--merge-etc` behaviour be a flag or the default?** For a conversion
   command that explicitly accepts a pre-built image, merging the running `/etc` is the
   correct default — the operator chose this command specifically because they want to
   preserve running-system state. It should not require an opt-in flag.

4. **How does the install-time `/etc` merge interact with the inspectah-generated
   Containerfile's `COPY` instructions?** The image already contains most of `/etc` via
   inspectah. The install-time merge then applies the diff between the image's `/usr/etc`
   and the running `/etc`. For files already correctly `COPY`'d by inspectah, the diff will
   be small or zero. For host-specific and secret files that inspectah excluded, the diff
   is exactly what needs to be applied. The two mechanisms are complementary, not redundant.

5. **What is the rollback story?** The LVM snapshot (Strategy E) covers the immediate
   failure case. For longer-term rollback (e.g., discovering a problem a week after
   migration), the old `/sysroot` content — including the original `/var` and `/etc` — is
   still on disk until `bootc-destructive-cleanup` is run. The operator should be strongly
   advised not to run cleanup until the migration is verified stable. `bootc-destructive-cleanup`
   does not touch `/sysroot/var` application data today, but this should be explicitly
   documented as part of the migration workflow.

6. **How does this interact with the fleet use case?** inspectah builds a single generic
   image. Each machine runs `from-existing-root --image <that-image>` independently,
   preserving its own local state. The image is the same across machines; the migration
   artifacts are machine-specific. This is the correct separation.
