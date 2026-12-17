# syntax=docker/dockerfile:1
# Custom GitHub Actions runner image for my home cluster's ARC scale set.
#
# The upstream actions/actions-runner image is intentionally minimal and lacks
# tools that ubuntu-latest ships and our workflows assume:
#   make + build-essential -> Makefile targets and Python C-extension builds
#   libatomic1             -> pnpm's prebuilt binary needs libatomic.so.1
#   docker compose plugin  -> the `docker compose` subcommand (compose smoke tests)
#   yq (mikefarah)         -> YAML queries in workflow steps
#   git-remote-gcrypt      -> `gcrypt::` git remotes (recall integration tests)
#
# arm64-only: the cluster nodes (and therefore the runners) are aarch64.
ARG RUNNER_VERSION=2.338.0
FROM ghcr.io/actions/actions-runner:${RUNNER_VERSION}

ARG COMPOSE_VERSION=v2.32.4
ARG YQ_VERSION=v4.54.1

USER 0:0

# hadolint ignore=DL3008
RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      build-essential \
      ca-certificates \
      curl \
      git \
      git-remote-gcrypt \
      jq \
      libatomic1 \
      make \
 && rm -rf /var/lib/apt/lists/*

# Docker Compose v2 as a CLI plugin (not packaged in the runner image). aarch64
# binary into a standard cli-plugins search path so `docker compose` resolves.
RUN mkdir -p /usr/local/lib/docker/cli-plugins \
 && curl -fsSL "https://github.com/docker/compose/releases/download/${COMPOSE_VERSION}/docker-compose-linux-aarch64" \
      -o /usr/local/lib/docker/cli-plugins/docker-compose \
 && chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

# mikefarah/yq (Ubuntu's `yq` package is the incompatible Python jq wrapper).
RUN curl -fsSL "https://github.com/mikefarah/yq/releases/download/${YQ_VERSION}/yq_linux_arm64" \
      -o /usr/local/bin/yq \
 && chmod +x /usr/local/bin/yq

# Upstream ships /home/runner as 777. Recent platformdirs refuses to create a
# cache directory under a home that another user can write to, which breaks
# tools such as pip-audit. Mode 755 keeps the home owned and writable by runner.
RUN chmod 755 /home/runner

USER 1001
