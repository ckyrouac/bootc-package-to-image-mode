# Summary: Migrating from Package Mode to Image Mode

This is a high-level summary intended for a brief presentation. For technical details see
the linked documents.

---

## The Problem

Red Hat Enterprise Linux has historically been managed in **package mode**: the OS is a
collection of RPM packages installed directly on the machine. Upgrading across major
versions (e.g. RHEL 8 → RHEL 10) is a multi-step, error-prone process that typically
requires significant downtime and carries risk of data loss or application breakage.

**Image mode** (bootc) is the modern alternative: the entire OS is packaged as a container
image, updated atomically, and rolled back instantly if something goes wrong. Upgrades
become a one-line change to a `Containerfile` and a container build — the same workflow
used to update applications.

The challenge: **how do you get from here to there** on a live production system, without
taking the applications offline and without losing any data?

---

## What We Want

A migration that:

- Converts the system from package mode to image mode
- Upgrades the OS to a new major version (e.g. RHEL 8 → RHEL 10) **at the same time**
- Keeps all application data intact (databases, config, home directories)
- Applications continue running normally after reboot — no manual data migration
- Allows rollback to the original package-mode system if anything goes wrong
- Produces a **reusable base image** that can be used to migrate a whole fleet of similar
  machines, not just one

---

## The Approach: Two Tools, One New Command

The migration uses two existing tools plus a proposed extension to `bootc`:

### 1. inspectah — generate the new image

[inspectah](INSPECTAH.md) scans the running system and produces a `Containerfile` that
describes how to rebuild it as a bootc image. It figures out which packages were installed
on top of the base OS, which config files were changed, which services are enabled, and
which users exist. The output is a clean, reviewable build recipe — not a raw snapshot of
the machine.

This `Containerfile` starts with `FROM rhel-bootc:10` (or whatever the target version is),
so **the major version upgrade happens automatically as part of the image build**. The
resulting image is generic enough to be used across multiple machines with similar
workloads.

### 2. `bootc install from-existing-root` — install the image, preserve the state

Today `bootc install from-existing-root` takes a snapshot of the running filesystem and
converts it into an image. The proposal is to **extend this command** to instead accept the
pre-built inspectah image and focus on installing it cleanly while preserving the running
system's state:

```bash
bootc install from-existing-root --image registry.example.com/myorg/rhel10-base:v1
```

This single command would:

1. Install the new RHEL 10 image via the standard bootc install pipeline
2. **Preserve `/var`** — application data, databases, and home directories are wired into
   the new system (using copy-on-write cloning on btrfs/XFS, or explicit partition wiring
   on ext4)
3. **Merge `/etc`** — the running system's configuration changes are carried forward into
   the new deployment using bootc's existing three-way merge algorithm, applied at install
   time rather than only at upgrade time
4. **Add a rollback boot entry** — the original package-mode kernel is preserved and added
   to the GRUB menu as a third option, so the operator can boot back into the old OS if
   needed

After a reboot the machine is running RHEL 10 in image mode, with all applications and
data intact.

---

## The Fleet Workflow

```
┌─────────────────────────────────────────────────────────┐
│  One time, per workload type:                           │
│                                                         │
│  1. Run inspectah on a representative machine           │
│     → generates Containerfile                           │
│                                                         │
│  2. Review and edit Containerfile                       │
│     → change FROM rhel-bootc:8 to FROM rhel-bootc:10   │
│     → remove machine-specific files                     │
│                                                         │
│  3. Build and push to a registry                        │
│     → registry.example.com/myorg/rhel10-base:v1        │
└─────────────────────────────────────────────────────────┘
                          │
                          │  same image used for all machines
                          ▼
┌─────────────────────────────────────────────────────────┐
│  Once per machine:                                      │
│                                                         │
│  4. bootc install from-existing-root                    │
│         --image registry.example.com/myorg/rhel10-base  │
│                                                         │
│     → installs RHEL 10 image                           │
│     → preserves /var data                               │
│     → merges /etc config                                │
│     → adds package-mode rollback boot entry             │
│                                                         │
│  5. Reboot                                              │
│     → running RHEL 10, image mode, data intact          │
│                                                         │
│  6. Verify, then remove rollback entry when ready       │
└─────────────────────────────────────────────────────────┘
```

---

## Rollback

If the migration fails or an application breaks, the operator selects
**"Previous OS — package-mode rollback"** from the GRUB boot menu. This boots the original
RHEL 8 kernel against the original filesystem — all data is intact, no recovery procedure
needed.

The rollback entry is preserved automatically across future `bootc upgrade` operations by
a small systemd service baked into the image. It is removed deliberately once the operator
is satisfied the migration is stable.

See [BOOTLOADER.md](BOOTLOADER.md) for details.

---

## What Still Needs to Be Built

This migration approach is technically feasible based on our research, but several pieces
do not exist yet and would need to be implemented:

| Piece | Status | Details |
|---|---|---|
| inspectah | Exists (beta) | [INSPECTAH.md](INSPECTAH.md) |
| `bootc install from-existing-root` (snapshot mode) | Exists (experimental) | [FROM-EXISTING-ROOT.md](FROM-EXISTING-ROOT.md) |
| `from-existing-root --image` (install pre-built image + preserve state) | **Does not exist** | [HYBRID.md](HYBRID.md) |
| `/var` data preservation inside `from-existing-root` | **Does not exist** | [HYBRID.md](HYBRID.md) |
| `/etc` three-way merge at install time | **Does not exist** | [HYBRID.md](HYBRID.md) |
| Package-mode rollback BLS entry | **Does not exist** | [BOOTLOADER.md](BOOTLOADER.md) |

The largest implementation effort is in `bootc` itself: extending `from-existing-root` to
accept a pre-built image and handle state preservation. The rest (inspectah integration,
rollback entry) can be layered on top.

---

## Further Reading

| Document | What it covers |
|---|---|
| [INSPECTAH.md](INSPECTAH.md) | How inspectah scans a system and generates a Containerfile; its gaps and limitations |
| [HYBRID.md](HYBRID.md) | The combined workflow in detail; `/var` and `/etc` preservation strategies |
| [BOOTLOADER.md](BOOTLOADER.md) | How the GRUB rollback entry works; the `loader.N` rotation problem and mitigation |
| [FROM-EXISTING-ROOT.md](FROM-EXISTING-ROOT.md) | The current `from-existing-root` implementation (snapshot mode) |
| [TECHNICALL-FEASIBILITY.md](TECHNICALL-FEASIBILITY.md) | Original broad feasibility analysis |
