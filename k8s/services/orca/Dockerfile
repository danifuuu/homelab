# syntax=docker/dockerfile:1
#
# Orca's headless server, not the Electron desktop app. The server tarball
# bundles its own Node runtime; this image only adds the agent CLIs and the
# usual shell/git tooling.
#
# Bump ORCA_VERSION and re-run .github/workflows/orca-image.yaml. The mobile
# app negotiates a protocol with the server, so keep the phone app updated when
# you bump this.
FROM node:24-bookworm-slim

ARG ORCA_VERSION=1.4.284
ARG CLAUDE_CODE_VERSION=2.1.332
ARG CODEX_VERSION=0.172.0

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

# The agent CLIs are updated by rebuilding this image. They install under
# /usr/local and run as the unprivileged orca user.
#
# npm 12 blocks dependency install scripts by default, and Claude Code needs
# its postinstall to replace the wrapper with the native binary. Install with
# --ignore-scripts and run that step explicitly so the build works on both npm
# 11 and 12.
RUN npm install -g --ignore-scripts --no-fund --no-audit \
      "@anthropic-ai/claude-code@${CLAUDE_CODE_VERSION}" \
      "@openai/codex@${CODEX_VERSION}" \
 && node /usr/local/lib/node_modules/@anthropic-ai/claude-code/install.cjs \
 && claude --version >/dev/null \
 && codex --version >/dev/null \
 && npm cache clean --force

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
