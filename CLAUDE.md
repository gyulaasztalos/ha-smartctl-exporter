# CLAUDE.md

Home Assistant app (formerly add-on) repository with one app, `smartctl_exporter/`: the
Prometheus community's [smartctl_exporter](https://github.com/prometheus-community/smartctl_exporter)
on the HA Alpine base image, published as prebuilt multi-arch images
(`ghcr.io/gyulaasztalos/ha-smartctl-exporter`, aarch64 + amd64).

## Layout

- `repository.yaml`: makes the repo an app repository.
- `smartctl_exporter/config.yaml`: the app manifest. Disks come from the `devices`
  option (schema `device`), so the Supervisor grants exactly the picked ones and
  protection mode stays on. Never `full_access`.
- `Dockerfile`: `apk add smartmontools` + the exporter release tarball, checked against
  its `sha256sums.txt`. `ARG SMARTCTL_EXPORTER_VERSION` is the single source of the
  exporter version (Renovate bumps it).
- `rootfs/etc/services.d/smartctl-exporter/{run,finish}`: s6 service; `run` turns the
  options into exporter flags with bashio.
- `apparmor.txt`: custom profile (+1 security rating). The exporter runs in a child
  profile with `sys_admin`/`sys_rawio` and the disk device nodes only.
- `README.md` (store intro), `DOCS.md` (Documentation tab), `CHANGELOG.md`,
  `icon.png` (128x128), `logo.png` (250x100), `translations/en.yaml`.

## Versions and releases

- App version = exporter version (`0.15.0`); app-only releases add a fourth number
  (`0.15.0.1`). Not `-1`: Home Assistant's version ordering puts `0.15.0-1` *before*
  `0.15.0`, so users would never be offered it.
- `version` in `config.yaml` is written by `release.yaml`, never by hand (except to
  move to a new exporter by hand, which must match the Dockerfile ARG).
- `release.yaml` runs on pushes to `main` that touch the Dockerfile, rootfs,
  `apparmor.txt` or `config.yaml`: waits for Lint, publishes the images via
  `build.yaml`, *then* writes `version` + a CHANGELOG entry (bot commit
  `Release X`), tags `vX` and creates the GitHub release. Images first, because HA
  offers the update as soon as `config.yaml` on `main` changes.
- Docs changes release nothing: HA reads README/DOCS/CHANGELOG/translations from the repo.

## CI

- `lint.yaml`: `frenck/action-app-linter` (what the Supervisor accepts), hadolint,
  shellcheck on the s6 scripts, `yamllint --strict`.
- `build.yaml`: builds both architectures on every PR; publishes when called by
  `release.yaml` (`skip-existing` never overwrites a published version).
- Renovate (`renovate.json`): exporter, base image, GitHub Actions; minor/patch
  automerge once checks pass.

Local checks:

```bash
uvx --from git+https://github.com/frenck/action-app-linter app-linter ./smartctl_exporter
yamllint --strict .
```

## Testing on real hardware

The owner's HA Yellow (NVMe system disk) is the test bed: copy `smartctl_exporter/`
to `/addons/<test-folder>/` over SSH with a different `slug`, `image` commented out
(so the Supervisor builds it locally) and another host port, install it as a local
app, pick `/dev/nvme0`, check `http://homeassistant.local.asztalos.net:<port>/metrics`.
The production instance there is scraped by the owner's Prometheus; don't stop it.
