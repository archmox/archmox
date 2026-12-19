# Archmox Installation Manual

> **Status: work in progress — not a production installation guide.** The repository contains experimental package definitions and build tooling, but a complete Archmox installation has not been verified. Do not use this project on a production host or a machine with data you cannot restore.

## Availability and safety

- **Binary repository:** unavailable for installation. The published database and signature URLs currently return the website HTML, not valid pacman repository files. Do not add the endpoint to `pacman.conf` or bypass signature checks.
- **ISO installer:** not released. Do not write a placeholder or unverified image to a disk.
- **Complete source build:** experimental. A successful individual package build does not establish that the whole stack installs or runs.
- **Network, storage, cluster, and service procedures:** not validated for Archmox. Generic upstream PVE commands should not be treated as tested Archmox instructions.

Never use `SigLevel = Optional TrustAll` for a remote repository, and do not run `pacman -Sy` as a stand-alone update. Do not install a stack with a wildcard such as `pacman -U *.pkg.tar.zst`.

## Prerequisites

Supported hardware requirements have not yet been established. For packaging experiments, use a disposable Arch Linux virtual machine or another test system with a recoverable snapshot. Keep production data and management networking out of scope.

## Installation methods

### Binary repository

There is currently no verified Archmox binary repository for end users. A working repository needs a valid pacman database, package files, and a trusted signing key with published fingerprint and rotation instructions. Until those are available and documented, do not configure the CDN as a pacman repository.

### Build from source (development only)

The PKGBUILDs are for development and porting work, not a supported full-stack installer. Review each package recipe and its dependencies before building it. Build only as an unprivileged user in a disposable environment; do not install the result on a production host.

`scripts/ci/build-all.sh` is an experimental CI orchestrator, not a safe installer. When run as root it can create a `builder` account and passwordless sudoers entry, write Debian compatibility files under `/usr/share/dpkg`, modify `/etc/pacman.conf`, configure a `TrustAll` local repository, run `pacman -Sy`, and install built packages. Do not run this script as root or on a host you care about. Its behavior and dependency graph must be made safe and reproducible before it can be recommended.

For a single-package experiment, inspect the relevant `PKGBUILD` and use `makepkg` from that package directory as a normal user. Resolve missing dependencies deliberately; package builds do not imply that services, the web UI, or the complete stack work.

### ISO installer

No supported Archmox ISO is currently available. The installer and image build remain work in progress. Do not follow generic disk-writing instructions until a verified image, checksum, and installation procedure are published.

## Post-installation configuration

No Archmox post-installation profile is currently validated. Do not apply generic network, storage, firewall, or cluster examples to a live host:

- restarting network services can disconnect remote access;
- `zpool create -f` and Ceph device-zap operations can destroy existing data;
- cluster creation and firewall rules can affect every node or expose management services.

Before these procedures are published, they must identify the target device/interface, preserve existing configuration, include recovery steps, and be tested on disposable systems.

## Web interface

Ports `8006` (PVE) and `8007` (PBS) are upstream target ports, not a verified Archmox service guarantee. No Archmox default credentials are supported by this manual. Do not expose these ports to untrusted networks. Consider the UI available only after a release-specific smoke test confirms the daemon, API, static assets, TLS, and login all work.

## Troubleshooting experimental builds

For diagnosis, collect the package versions, the relevant unit status and journal, and whether the expected local port is listening. Prefer read-only checks first. Do not restart services, change networking, alter storage, or open firewall ports until the failure is understood and a recovery path is available.

## Release readiness checklist

Before this document can provide an end-user installation procedure, the project needs to publish and verify:

1. a signed binary repository and signing-key instructions;
2. a complete dependency-resolved package set;
3. a clean-install test in a disposable Arch Linux environment;
4. service startup and web UI login smoke tests;
5. non-destructive network/storage examples with recovery guidance; and
6. an ISO only after image checksums and installation behavior are tested.

## References

- [Arch Linux Installation Guide](https://wiki.archlinux.org/title/Installation_guide)
- [Proxmox VE Installation Guide](https://pve.proxmox.com/wiki/Installation)
- [Archmox repository](https://github.com/archmox/archmox)
- [Archmox package build script](https://github.com/archmox/archmox/blob/main/scripts/ci/build-all.sh)
