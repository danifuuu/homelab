# syntax=docker/dockerfile:1
#
# Orca's headless server, not the Electron desktop app. The server tarball
# bundles its own Node runtime; this image adds OpenCode and the usual
# shell/git tooling.
#
# Bump ORCA_VERSION and re-run .github/workflows/orca-image.yaml. The mobile
# app negotiates a protocol with the server, so keep the phone app updated when
# you bump this.
FROM node:26-bookworm-slim

ARG ORCA_VERSION=1.4.315
ARG OPENCODE_VERSION=2.6.4
ARG KUBECTL_VERSION=v1.35.12
ARG FLUX_VERSION=2.10.2
ARG KUSTOMIZE_VERSION=5.8.3

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      bash \
      build-essential \
      ca-certificates \
      curl \
      gh \
      git \
      jq \
      less \
      openssh-client \
      pkg-config \
      procps \
      python3 \
      python3-venv \
      ripgrep \
      tini \
      unzip \
      xz-utils \
 && rm -rf /var/lib/apt/lists/*

# OpenCode 2 ships as platform-specific npm packages that contain a native
# binary. Install the linux-x64 bundle directly; no npm install is needed.
# (The Node base is kept for project work and npm-based MCP servers.)
#
# Orca launches the OpenCode 2 terminal integration as `opencode2`, using the
# legacy shim the official installer creates. Without it, terminal tabs fail
# with `opencode2: command not found` even though `opencode` works.
RUN set -eux; \
    curl -fsSL -o /tmp/opencode.tgz \
      "https://registry.npmjs.org/@opencode/cli-linux-x64/-/cli-linux-x64-${OPENCODE_VERSION}.tgz"; \
    tar -xzf /tmp/opencode.tgz -C /tmp; \
    install -m 0755 /tmp/package/bin/opencode /usr/local/bin/opencode; \
    printf '#!/bin/sh\nexec /usr/local/bin/opencode "$@"\n' > /usr/local/bin/opencode2; \
    chmod 0755 /usr/local/bin/opencode2; \
    rm -rf /tmp/package /tmp/opencode.tgz; \
    opencode --version; \
    opencode2 --version

# Cluster tooling for the read-only ServiceAccount. Versions track the
# cluster/server and the repo's Flux/kustomize versions.
RUN set -eux; \
    curl -fsSLo /tmp/kubectl "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"; \
    echo "$(curl -fsSL "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl.sha256")  /tmp/kubectl" | sha256sum -c -; \
    install -m 0755 /tmp/kubectl /usr/local/bin/kubectl; \
    curl -fsSLo "/tmp/flux_${FLUX_VERSION}_linux_amd64.tar.gz" "https://github.com/fluxcd/flux2/releases/download/v${FLUX_VERSION}/flux_${FLUX_VERSION}_linux_amd64.tar.gz"; \
    curl -fsSLo "/tmp/flux_${FLUX_VERSION}_checksums.txt" "https://github.com/fluxcd/flux2/releases/download/v${FLUX_VERSION}/flux_${FLUX_VERSION}_checksums.txt"; \
    sum="$(grep "flux_${FLUX_VERSION}_linux_amd64.tar.gz" "/tmp/flux_${FLUX_VERSION}_checksums.txt")"; \
    test -n "$sum"; \
    (cd /tmp && printf '%s\n' "$sum" | sha256sum -c -); \
    tar -xzf "/tmp/flux_${FLUX_VERSION}_linux_amd64.tar.gz" -C /tmp flux; \
    install -m 0755 /tmp/flux /usr/local/bin/flux; \
    curl -fsSLo "/tmp/kustomize_v${KUSTOMIZE_VERSION}_linux_amd64.tar.gz" "https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2Fv${KUSTOMIZE_VERSION}/kustomize_v${KUSTOMIZE_VERSION}_linux_amd64.tar.gz"; \
    curl -fsSLo "/tmp/kustomize_v${KUSTOMIZE_VERSION}_checksums.txt" "https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2Fv${KUSTOMIZE_VERSION}/checksums.txt"; \
    sum="$(grep "kustomize_v${KUSTOMIZE_VERSION}_linux_amd64.tar.gz" "/tmp/kustomize_v${KUSTOMIZE_VERSION}_checksums.txt")"; \
    test -n "$sum"; \
    (cd /tmp && printf '%s\n' "$sum" | sha256sum -c -); \
    tar -xzf "/tmp/kustomize_v${KUSTOMIZE_VERSION}_linux_amd64.tar.gz" -C /tmp kustomize; \
    install -m 0755 /tmp/kustomize /usr/local/bin/kustomize; \
    rm -f /tmp/kubectl "/tmp/flux_${FLUX_VERSION}_linux_amd64.tar.gz" "/tmp/flux_${FLUX_VERSION}_checksums.txt" /tmp/flux "/tmp/kustomize_v${KUSTOMIZE_VERSION}_linux_amd64.tar.gz" "/tmp/kustomize_v${KUSTOMIZE_VERSION}_checksums.txt" /tmp/kustomize; \
    kubectl version --client; \
    flux --version; \
    kustomize version

# Verify the release asset against the published checksum before unpacking.
RUN set -eux; \
    curl -fsSL -o /tmp/orca-server-linux-x64.tar.gz \
      "https://github.com/stablyai/orca/releases/download/v${ORCA_VERSION}/orca-server-linux-x64.tar.gz"; \
    curl -fsSL -o /tmp/orca-server-sha256sums.txt \
      "https://github.com/stablyai/orca/releases/download/v${ORCA_VERSION}/orca-server-sha256sums.txt"; \
    sum="$(grep ' orca-server-linux-x64\.tar\.gz$' /tmp/orca-server-sha256sums.txt)"; \
    test -n "$sum"; \
    (cd /tmp && printf '%s\n' "$sum" | sha256sum -c -); \
    mkdir -p /opt; \
    tar -xzf /tmp/orca-server-linux-x64.tar.gz -C /opt; \
    ln -s "/opt/orca-server-${ORCA_VERSION}-linux-x64/bin/orca-ide" /usr/local/bin/orca-ide; \
    rm -f /tmp/orca-server-linux-x64.tar.gz /tmp/orca-server-sha256sums.txt

# UID/GID 1001 match the pod securityContext. Orca refuses a data root that is
# accessible to other users, so keep /home/orca private.
RUN groupadd --gid 1001 orca \
 && useradd --uid 1001 --gid 1001 --create-home --shell /bin/bash orca \
 && mkdir -p /home/orca/.config /home/orca/.local/share /home/orca/.orca-data /home/orca/.tmp \
 && chown -R 1001:1001 /home/orca \
 && chmod 700 /home/orca /home/orca/.orca-data

ENV HOME=/home/orca \
    XDG_CONFIG_HOME=/home/orca/.config \
    XDG_DATA_HOME=/home/orca/.local/share \
    ORCA_USER_DATA_PATH=/home/orca/.orca-data \
    TMPDIR=/home/orca/.tmp \
    PATH=/usr/local/bin:/home/orca/.local/bin:/usr/local/sbin:/usr/sbin:/usr/bin:/sbin:/bin \
    LANG=C.UTF-8 \
    TERM=xterm-256color \
    DISABLE_AUTOUPDATER=1

USER 1001:1001
EXPOSE 6768
ENTRYPOINT ["/usr/bin/tini", "--", "orca-ide"]
CMD ["serve", "--bind", "0.0.0.0", "--port", "6768"]
