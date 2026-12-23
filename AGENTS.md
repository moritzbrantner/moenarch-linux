# Moenarch Linux

An Arch-based distribution built with Archiso. `ARCHITECTURE.md` describes the system, `CONTRIBUTING.md` the workflow.

## Boundaries

- `docs/DECISION-ATLAS.md` records what the owner approved. Questions in it are open: ask, do not decide. `docs/ROADMAP.md` orders work and approves nothing by itself.
- Arch owns the kernel, pacman, systemd and the base packages. This repository owns identity, image composition, installation, defaults and verification (`archiso/moenarch`).
- The live desktop never starts an installation by itself, and a standard installation works without internet access.
- An ISO from CI is a development artifact. Publishing one is an owner action.

## Checks

`tests/validate-profile` is quick. `scripts/test-iso-boot` boots a built image in QEMU and needs an ISO and `qemu-system-x86`. A green profile check does not prove that the image boots.
