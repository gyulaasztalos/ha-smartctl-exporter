# Home Assistant App: smartctl exporter

Prometheus exporter for the S.M.A.R.T. health of your disks.

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]

## About

This app runs the official [smartctl_exporter][exporter] from the Prometheus
community on your Home Assistant host. It reads the S.M.A.R.T. data of the
disks you pick with `smartctl` and serves it as Prometheus metrics on port
9633: health status, wear, temperature, media errors, power-on time and more.

Point your Prometheus (or Grafana Alloy, VictoriaMetrics, ...) at it and use
the dashboards and alerts written for smartctl_exporter as they are.

You pick each disk in the app configuration, and the Supervisor grants the app
exactly those disks. Protection mode stays on.

[exporter]: https://github.com/prometheus-community/smartctl_exporter
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
