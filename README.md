# Archmox

**Open Source Virtualization Stack for Arch Linux — sponsored by the AcreetionOS Project**

Archmox is an experimental effort to port parts of the Proxmox ecosystem — Proxmox
VE, Proxmox Backup Server, and Proxmox Mail Gateway — to Arch Linux. The repository
contains work-in-progress PKGBUILDs, build tooling, and documentation. A supported
binary repository and installation ISO are not currently available.

## Status

Work in progress. Package definitions and build tooling are incomplete and have
not established a supported, end-to-end installation. Treat builds as development
experiments in a disposable Arch Linux environment. Do not use this repository as
a production installer. See [docs/architecture/overview.md](docs/architecture/overview.md)
for the intended architecture.

## Repository Layout

| Path | Description |
|------|-------------|
| `packages/core/` | Shared Rust/Perl/JS foundations (`proxmox-rs`, `pve-common`, widget toolkit, i18n) |
| `packages/pve/` | Proxmox VE service layer (cluster, storage, firewall, HA, manager, …) |
| `packages/pbs/` | Proxmox Backup Server components |
| `packages/pmg/` | Proxmox Mail Gateway components |
| `packages/infra/` | Infrastructure: QEMU, LXC, ZFS, Ceph, Corosync, OVS, firmware, … |
| `iso/` | archiso profile + airootfs overlay for the installation ISO |
| `kernel/` | Kernel patch series and configs |
| `meta/` | Stack manifests and submodule bookkeeping |
| `scripts/ci/` | Package building and repository database tooling |
| `scripts/release/` | ISO release tooling |
| `tests/` | Unit, integration, and stress test harnesses |
| `docs/` | Architecture docs, manuals, porting guides, API references |
| `website/`, `worker/` | Cloudflare Pages site and API worker |

## Development status

There is no end-user quick-start yet. Package recipes and `scripts/ci/build-all.sh`
are experimental; the build script is not a safe installer and can modify host-wide
package-manager configuration and install packages when run as root. Do not run it
with `sudo` or on a production host. For package-development work, use a disposable
Arch Linux environment, inspect the specific `PKGBUILD`, and build it as an
unprivileged user with `makepkg`.

Do not configure a remote repository with `SigLevel = Optional TrustAll`, do not
run `pacman -Sy` by itself, and do not install an unverified collection of packages.
See the [installation status and safety notes](docs/manuals/installation.md).

## ISO

A supported Archmox ISO has not been released. Image creation scripts are
experimental and are not an installation path for end users.

## Running Tests

```sh
bash tests/run-tests.sh           # everything that does not need root
sudo bash tests/run-tests.sh      # includes integration checks
```

## Binary Repository

The public binary repository is not ready for end-user use. Do not add its URL to
`pacman.conf` until the project publishes a valid pacman database, package
signatures, and trusted-key instructions. Never bypass package verification with
`TrustAll`.

## Documentation

- [Architecture Overview](docs/architecture/overview.md)
- [Storage Architecture](docs/architecture/storage.md)
- [Cluster & HA Architecture](docs/architecture/cluster.md)
- [Installation Manual](docs/manuals/installation.md)
- [Configuration Manual](docs/manuals/configuration.md)
- [Maintenance Manual](docs/manuals/maintenance.md)
- [PVE Port Guide](docs/porting-guides/pve-port.md)
- [PBS Port Guide](docs/porting-guides/pbs-port.md)
- [PMG Port Guide](docs/porting-guides/pmg-port.md)

## License

AGPL-3.0 — see [LICENSE](LICENSE). Upstream components retain their original
licenses (AGPL-3.0, GPL-2.0, CDDL, LGPL-2.1, etc.), carried through each package.
