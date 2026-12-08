# https://developers.home-assistant.io/docs/apps/configuration
ARG BUILD_FROM=ghcr.io/home-assistant/base:3.24
FROM ${BUILD_FROM}

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# The bundled exporter. Renovate bumps it; the Release workflow then publishes
# the app with the same version.
# renovate: datasource=github-releases depName=prometheus-community/smartctl_exporter
ARG SMARTCTL_EXPORTER_VERSION=0.15.0
ARG TARGETARCH

WORKDIR /tmp

# hadolint ignore=DL3018
RUN \
    case "${TARGETARCH}" in \
        amd64 | arm64) ;; \
        *) echo "Unsupported TARGETARCH: '${TARGETARCH}', build with Docker BuildKit" && exit 1 ;; \
    esac \
    && apk add --no-cache smartmontools \
    && ARCHIVE="smartctl_exporter-${SMARTCTL_EXPORTER_VERSION}.linux-${TARGETARCH}" \
    && RELEASE="https://github.com/prometheus-community/smartctl_exporter/releases/download/v${SMARTCTL_EXPORTER_VERSION}" \
    && curl -sSLf -o "${ARCHIVE}.tar.gz" "${RELEASE}/${ARCHIVE}.tar.gz" \
    && curl -sSLf -o sha256sums.txt "${RELEASE}/sha256sums.txt" \
    && grep " ${ARCHIVE}.tar.gz\$" sha256sums.txt | sha256sum -c - \
    && tar -xzf "${ARCHIVE}.tar.gz" \
    && install -m 0755 "${ARCHIVE}/smartctl_exporter" /usr/local/bin/smartctl_exporter \
    && rm -rf /tmp/*

WORKDIR /

COPY rootfs /

# The Supervisor restarts the app when this fails (the replacement for watchdog)
HEALTHCHECK --interval=60s --timeout=10s --start-period=30s --retries=3 \
    CMD ["curl", "-fsS", "-o", "/dev/null", "http://127.0.0.1:9633/"]

LABEL \
    org.opencontainers.image.title="Home Assistant App: smartctl exporter" \
    org.opencontainers.image.description="Prometheus exporter for the S.M.A.R.T. health of your disks" \
    org.opencontainers.image.source="https://github.com/gyulaasztalos/ha-smartctl-exporter" \
    org.opencontainers.image.licenses="MIT"
