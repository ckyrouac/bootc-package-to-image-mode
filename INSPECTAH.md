# inspectah: Technical Feasibility for Package-to-Image-Mode Conversion

**Date:** 2026-06-22  
**Tool:** [inspectah](https://github.com/marrusl/inspectah) v0.8.6-beta.3  
**Status:** Active prototype / pre-1.0 beta

---

## What inspectah Does

inspectah is an RPM-based system scanner that generates a `Containerfile` (and supporting
build artifacts) to reconstruct the running host as a
[bootc](https://containers.github.io/bootc/) image.

The core mechanism is **baseline subtraction**: inspectah pulls the target bootc base image,
runs `rpm -qa` inside it, then compares that list against the host's installed packages. Only
the *delta* — packages, config changes, and customizations the operator added on top of the
base OS — appears in the generated Containerfile. The result is not a raw system snapshot but
a reproducible build recipe.

This positions inspectah as the **Containerfile-first** approach to migration, complementary
to the black-box snapshot approach used by `bootc install from-existing-root` (see
[FROM-EXISTING-ROOT.md](FROM-EXISTING-ROOT.md)).

---

## Expected Workflow

### 1. Scan the running system

Run inspectah on the host as root. It connects to the bootc base image registry, extracts the
baseline package list, and runs 11 parallel inspectors against the live system.

```bash
sudo inspectah scan
# or, targeting a specific base image:
sudo inspectah scan --base-image registry.redhat.io/rhel9/rhel-bootc:9.6
```

The scan produces a compressed tarball (e.g. `hostname-20260622-143000.tar.gz`) containing:

- `Containerfile` — the primary build artifact
- A config file tree (files to be `COPY`'d into the image)
- `audit-report.md` / `audit-report.html` — human-readable summary of what was found
- `secrets-review.md` — files excluded from the build for security reasons
- A JSON snapshot for later re-processing

### 2. Review and refine

Open the web-based review UI to inspect findings, confirm or dismiss items, and resolve
flagged issues before building:

```bash
inspectah refine hostname-*.tar.gz
# or, in a terminal-only environment:
inspectah refine --tui hostname-*.tar.gz
```

The refine step is where the operator handles the gaps described below — deciding how to deal
with non-RPM software, reviewing `/etc` diffs, confirming user accounts, etc.

### 3. Edit the Containerfile

The generated Containerfile is a starting point, not a finished product. Before building, the
operator should review it and address any `# FIXME` or `# WARNING` comments left by
inspectah. Common manual steps include:

- Staging non-RPM binaries or application data into the build context
- Handling secrets that were intentionally excluded
- Verifying `/etc` config files that were modified but may conflict with base image defaults
- Removing or adapting items that do not belong in an image (e.g. host-specific SSH host keys)

### 4. Build the image

```bash
inspectah build hostname-*.tar.gz --tag registry.example.com/myorg/myhost:v1
# or, to preview the build command without running it:
inspectah build hostname-*.tar.gz --tag registry.example.com/myorg/myhost:v1 --dry-run
```

This invokes `podman build` using the generated Containerfile and the extracted config file
tree as the build context, then pushes the result to the registry.

### 5. Install to the running system

Once the image is in a registry, use standard bootc tooling to switch the running host to
image mode:

```bash
sudo podman run --rm --privileged --pid=host \
    -v /:/target -v /dev:/dev \
    --security-opt label=type:unconfined_t \
    registry.example.com/myorg/myhost:v1 \
    bootc install to-existing-root \
        --target-imgref registry.example.com/myorg/myhost:v1
sudo systemctl reboot
```

After reboot the system is managed by bootc. Future updates are built by modifying the
Containerfile and pushing a new image; `bootc upgrade` pulls and stages it.

---

## What inspectah Handles Well

| Category | Coverage |
|---|---|
| **RPM packages** | Full delta vs. base image; leaf vs. auto-dependency classification; version drift detection; GPG keys; module streams; package groups |
| **`/etc` config files** | Full directory walk; RPM-owned-but-modified files via `rpm -Va`; files categorized by type (network, auth, security, etc.) |
| **systemd services** | Enable/disable/mask state changes vs. preset defaults; drop-in override snippets |
| **Users and groups** | Non-system users (UID 1000–59999), groups, sudoers, SSH authorized keys |
| **Scheduled tasks** | System and per-user cron jobs, systemd timers, `at` jobs; cron-to-timer conversion |
| **Firewall** | firewalld zones and direct rules |
| **Kernel / boot** | Kernel args (rendered as `kargs.d` TOML for bootc), sysctl overrides, loaded kernel modules, tuned profiles, locale, timezone |
| **SELinux** | Mode, boolean overrides, custom fcontext rules, port labels, FIPS detection, PAM file detection |
| **Container workloads** | Quadlet unit files, Flatpak apps, docker-compose discovery |
| **Non-RPM software** | Inventory of ELF binaries in `/opt`/`/srv`/`/usr/local`, Python venvs, pip, npm, Ruby gems; detected and reported |
| **Secrets** | Automatic redaction pipeline; `secrets-review.md` output; opt-in `--preserve` flags |
| **RHEL subscriptions** | Entitlement certs and `rhsm.conf` (with `--preserve subscription`) |

---

## Known Gaps and Problem Areas

### Non-RPM content

inspectah *detects* non-RPM software (ELF binaries, Python venvs, npm apps, etc.) but the
Containerfile entries for these are **advisory stubs only** — comments and `# FIXME` markers,
not working `COPY` or `RUN` instructions. The source files are not included in the build
context.

The operator must manually decide for each non-RPM item:
- Whether to `COPY` the binary into the image (and whether its shared library dependencies
  are satisfied)
- Whether to rebuild from source in a multi-stage build
- Whether to install via a package manager (`pip install`, `npm install`, etc.)
- Whether the item belongs in the image at all

This is the largest single gap. Systems with significant in-house or third-party software
installed outside the RPM database will require substantial manual work after the scan.

There is also a known false-positive problem: RPM-installed packages that ship `.dist-info`
directories (e.g. Python packages installed via an RPM) are misidentified as pip-installed
packages. This has not yet been fixed.

### Home directory and user data

inspectah captures user and group metadata (accounts, sudoers, SSH keys) but does **not**
capture home directory contents. Files in `/home/user/` — shell configs, application data,
personal dotfiles — are not included in the generated Containerfile.

This is correct behavior for an image-mode system: user data belongs in `/var/home` (writable
persistent storage), not baked into the image. However, it means the migration process must
account for how existing home directory content is preserved. If the host is converted
in-place with `bootc install to-existing-root`, the `/var/home` data survives on disk. If the
image is deployed to a fresh machine, the operator must migrate user data separately.

### `/etc` configuration

The `/etc` diff is one of inspectah's strongest areas, but several nuances require operator
attention:

- **Host-specific files**: SSH host keys (`/etc/ssh/ssh_host_*`), machine ID
  (`/etc/machine-id`), hostname (`/etc/hostname`), and DHCP leases should generally *not* be
  baked into an image. inspectah flags many of these as sensitive but the operator must verify.
- **Secrets in config files**: Database passwords, API keys, or LDAP bind credentials
  embedded in config files may be detected and redacted, but the redaction is pattern-based
  and is not guaranteed to catch everything. The `secrets-review.md` output must be reviewed
  manually.
- **Files modified by RPM scriptlets**: Some `/etc` files are modified at install time by RPM
  `%post` scripts. inspectah sees the modified result and includes it, which is usually
  correct but can embed host-specific values.
- **Merge conflicts with base image**: Config files that exist both in the base image and on
  the host (with different content) are `COPY`'d from the host. If a future base image update
  changes the same file, the `COPY` will silently override the upstream change. This is a
  general image-mode footgun, not specific to inspectah.

### systemd unit files

New `.service`, `.timer`, or `.socket` files dropped into `/etc/systemd/system/` are captured
as config files and `COPY`'d into the image. However, inspectah does not currently
*semantically* distinguish a custom unit file from an ordinary config file — it does not flag
them as "this unit may need special attention" or validate the unit's `ExecStart=` paths
against what is installed in the image.

### Rollback

inspectah generates a build artifact; it does not perform the migration itself. Rollback
capability depends entirely on the bootc tooling used for installation:

- **If `bootc install to-existing-root` is used**: The old OS root is accessible at `/sysroot`
  after the first boot. bootc preserves the previous deployment and `bootc rollback` can revert
  to it within the same image lineage. However, rolling back from image mode to the original
  package-mode system is not supported by bootc today — the old root is there but there is no
  automated path to boot it.
- **No automatic rollback to package mode**: If the converted system fails to boot or behaves
  incorrectly, recovery requires either booting from rescue media and reinstalling, or having
  a pre-conversion disk snapshot at the hypervisor/storage level. inspectah provides no
  mechanism for this.

The inspectah-generated image does have a meaningful advantage here over the `from-existing-root`
black-box snapshot: because it is a proper `FROM <base-image>` Containerfile build, the image
is layered and future `bootc rollback` between image versions works correctly.

### RHEL subscriptions and registry auth

- The generated Containerfile's `dnf install` steps require the image to be buildable without
  a subscription on the build host, or the build environment must supply subscription
  credentials separately. The `--preserve subscription` flag copies entitlement material into
  the build context but this is host-specific and not portable to other build machines.
- Container registry authentication (`~/.config/containers/auth.json`,
  `/etc/containers/registries.conf`, mirror configurations) is not detected by inspectah.
  Systems that pull container images from private registries or internal mirrors will need
  this configured separately in the image.

### Network interface naming

inspectah does not detect whether the host uses legacy `eth*`-style NIC names. After
`bootc switch` on a multi-NIC system, the kernel's predictable network interface naming may
assign different names to the physical NICs, breaking network connectivity. This is flagged
in the inspectah roadmap as a high-priority gap with no implementation yet.

### PAM and Kerberos

- PAM configuration files are captured and `COPY`'d, but the PAM stack is not parsed.
  Third-party PAM modules (e.g. `pam_radius`, `pam_duo`, `pam_ldap`) installed as RPMs would
  be picked up via the RPM delta, but modules installed outside the RPM database are detected
  only as non-RPM binaries, not as PAM modules specifically.
- `/etc/krb5.conf` is classified but Kerberos keytabs (`/etc/krb5.keytab` and service
  keytabs) are not specifically flagged as requiring re-enrollment on the target system.

### Storage and LVM

inspectah reads `/etc/fstab` and LVM metadata but does not generate Containerfile content for
storage configuration. Custom mount points, LVM volumes, and RAID arrays are documented in
the audit report but the operator is responsible for ensuring the target system's storage
layout is compatible before running `bootc install`.

### What inspectah cannot do

- It only works on **RPM-based systems** (RHEL 9+, CentOS Stream, Fedora). No Debian/Ubuntu.
- It does not perform the migration — it generates artifacts. `bootc install` or `bootc switch`
  must be run separately.
- It cannot generate a Containerfile for a system that has diverged so far from a known bootc
  base image that a sensible baseline subtraction is not possible (e.g. an ancient RHEL 7
  system, or a system running a kernel version with no corresponding base image).
- The generated Containerfile is not guaranteed to build successfully on the first attempt.
  Dependency gaps, missing non-RPM files, or conflicts between `COPY`'d config files and RPM
  `%post` scriptlets in the base image can cause build failures that require manual resolution.

---

## Comparison with `bootc install from-existing-root`

| | inspectah | from-existing-root |
|---|---|---|
| **Approach** | Containerfile-first: build recipe from baseline subtraction | Black-box snapshot of the running filesystem |
| **Long-term maintainability** | High — upgrade by changing `FROM` line and rebuilding | Low — opaque single-layer image, no upgrade path |
| **Non-RPM content** | Detected but requires manual staging | Captured verbatim (included in snapshot) |
| **Home directories** | Not captured (correct for image mode) | Captured and converted to `/var/home` |
| **Migration effort** | Higher upfront — operator must review and fix the Containerfile | Lower upfront — one command, then reboot |
| **Build requirements** | Needs a registry and a build host | Needs `buildah` and `podman` on the host |
| **Rollback** | Standard bootc rollback between image versions | No automated rollback to package mode |
| **Best for** | Systems where long-term image manageability matters | Quick proof-of-concept or one-shot migration |

The two tools are complementary. A practical migration path could be:

1. Use `from-existing-root` to get the system running in image mode quickly.
2. In parallel, run inspectah to generate a proper Containerfile.
3. Review and fix the Containerfile, build and push the image.
4. Use `bootc switch` to move the host from the snapshot image to the Containerfile-based image.

---

## Overall Feasibility Assessment

inspectah makes the Containerfile-first migration approach **technically feasible** for
standard RHEL/Fedora systems with conventional package-based software stacks. The baseline
subtraction model is sound and the coverage of RPM packages, `/etc` config, services, users,
and kernel configuration is broad.

The primary limitations are:

1. **Non-RPM content requires manual work** — no tool can fully automate migrating software
   installed outside the RPM database into a reproducible image build.
2. **The generated Containerfile is a starting point**, not a finished product. Operator
   review and iteration are essential.
3. **Host-specific data** (SSH host keys, machine ID, home directories, secrets in config
   files) must be handled deliberately — the tool helps identify these but cannot decide for
   the operator what belongs in an image vs. what belongs in persistent storage.

For a typical server with a well-defined RPM-installed software stack, inspectah can
substantially reduce the manual effort of writing a Containerfile from scratch. For systems
with heavy non-RPM customization, it is more useful as an inventory and audit tool than as a
Containerfile generator.
