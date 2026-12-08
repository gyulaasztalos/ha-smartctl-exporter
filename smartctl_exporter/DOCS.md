# Home Assistant App: smartctl exporter

## Installation

1. Add this repository to your app store:

   [![Open your Home Assistant instance and show the add app repository dialog with this repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fgyulaasztalos%2Fha-smartctl-exporter)

2. Install the **smartctl exporter** app.
3. Under **Configuration**, pick the disks to monitor (see below) and save.
4. Start the app and open `http://<home-assistant-host>:9633/metrics`.

## Configuration

```yaml
devices:
  - /dev/nvme0
  - /dev/sda
interval: 60s
log_level: info
```

### Option: `devices` (required)

The disks to monitor, picked from the hardware Home Assistant knows about.

- **NVMe drives:** pick the controller, `/dev/nvme0`, `/dev/nvme1`, ...
- **SATA and SAS disks:** pick the disk, `/dev/sda`, `/dev/sdb`, ...
- **USB disks:** pick the disk as well. Whether `smartctl` can read it depends
  on the USB bridge; many cheap enclosures do not pass S.M.A.R.T. through.

Home Assistant never hands an app the block device of the disk it runs from.
For an NVMe system disk that does not matter: the controller (`/dev/nvme0`)
is a different device and carries all of its S.M.A.R.T. data. A SATA system
disk cannot be monitored.

The app grants nothing beyond the disks listed here: no full hardware access,
and protection mode stays on.

### Option: `interval`

How often `smartctl` reads the disks: a number followed by `s`, `m` or `h`.
Default `60s`. Disks that are asleep are not woken up.

### Option: `log_level`

`debug`, `info` (default), `warn` or `error`.

## Network

The metrics are served on port 9633 (`/metrics`), without authentication.
Change the host port under **Network** if 9633 is taken. Anything that can
reach your Home Assistant host can read them; they hold disk models, serial
numbers and health data, nothing that grants access.

## Prometheus

```yaml
scrape_configs:
  - job_name: smartctl
    scrape_interval: 60s
    scrape_timeout: 30s
    static_configs:
      - targets:
          - homeassistant.local:9633
        labels:
          nodename: homeassistant
```

The metrics are the exporter's own, so the published smartctl_exporter
dashboards and alerts work unchanged. Many of them pick the host by a
`nodename` label, hence the example above.

## Versions

The app version follows the bundled smartctl_exporter release: app `0.15.0`
ships exporter `0.15.0`. Releases of the app alone add a fourth number
(`0.15.0.1`, `0.15.0.2`, ...). The changelog lists what each release changed.

## Support

Open an issue at
<https://github.com/gyulaasztalos/ha-smartctl-exporter/issues>.

## License

MIT License. smartctl_exporter is licensed under the Apache License 2.0 and
smartmontools under the GPL 2.0.
