# smartctl exporter for Home Assistant

[![Release][release-shield]][release]
[![Lint][lint-shield]][lint]
[![Build][build-shield]][build]
[![License][license-shield]](LICENSE)

A Home Assistant app (formerly add-on) that runs the Prometheus community's
[smartctl_exporter][exporter], so Prometheus can watch the S.M.A.R.T. health of
the disks in your Home Assistant host.

[![Open your Home Assistant instance and show the add app repository dialog with this repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fgyulaasztalos%2Fha-smartctl-exporter)

## Apps

### [smartctl exporter](./smartctl_exporter)

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]

- Metrics on port 9633, in the exporter's own format: published
  smartctl_exporter dashboards and alerts work unchanged.
- You pick each disk; the Supervisor grants exactly those. No full hardware
  access, protection mode stays on.
- NVMe system disks work through their controller (`/dev/nvme0`).
- Prebuilt, signed images for aarch64 and amd64 on GHCR.

See the [documentation](./smartctl_exporter/DOCS.md).

## Versions

The app version is the bundled smartctl_exporter version (`0.15.0`), with a
fourth number for releases of the app alone (`0.15.0.1`). Renovate picks up new
exporter releases, and each merged change is released automatically.

[exporter]: https://github.com/prometheus-community/smartctl_exporter
[release-shield]: https://img.shields.io/github/v/release/gyulaasztalos/ha-smartctl-exporter
[release]: https://github.com/gyulaasztalos/ha-smartctl-exporter/releases
[lint-shield]: https://github.com/gyulaasztalos/ha-smartctl-exporter/actions/workflows/lint.yaml/badge.svg
[lint]: https://github.com/gyulaasztalos/ha-smartctl-exporter/actions/workflows/lint.yaml
[build-shield]: https://github.com/gyulaasztalos/ha-smartctl-exporter/actions/workflows/build.yaml/badge.svg
[build]: https://github.com/gyulaasztalos/ha-smartctl-exporter/actions/workflows/build.yaml
[license-shield]: https://img.shields.io/github/license/gyulaasztalos/ha-smartctl-exporter
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
