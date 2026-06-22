# bootc-package-to-image-mode

This repo gathers data — heavily AI assisted — on the technical feasibility of converting a package mode system to an image mode (bootc) system.

The goal is to understand whether automated package-to-image migration is realistic, what the hard constraints are, and what a migration workflow might look like.

See [SUMMARY.md](SUMMARY.md) for a high-level overview suitable for a presentation.

See [FROM-EXISTING-ROOT.md](FROM-EXISTING-ROOT.md) for details on converting a live running system with a single command.

See [INSPECTAH.md](INSPECTAH.md) for details on creating a Containerfile from a running system which can later be installed.

See [HYBRID.md](HYBRID.md) for a combined approach: use inspectah to build a clean, fleet-ready base image, then install it with `bootc install to-existing-root` while preserving mutable state from the original system.

See [BOOTLOADER.md](BOOTLOADER.md) for how to preserve the package-mode system as a third boot entry alongside the two normal bootc entries, enabling rollback to the original OS without modifying bootupd or ostree.
