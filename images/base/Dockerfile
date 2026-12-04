# Hermes + Claude Code + the DirectSDK provider. Every repo image builds on this.
# Upstream nousresearch/hermes-agent does the heavy lifting; we only add what lanes need.
ARG HERMES_TAG=stable
FROM nousresearch/hermes-agent:${HERMES_TAG}
USER root
RUN apt-get update && apt-get install -y --no-install-recommends \
      gh jq ripgrep unzip xz-utils zip curl ca-certificates build-essential tmux \
    && rm -rf /var/lib/apt/lists/*
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /usr/local/bin/
# The image's npm keeps its global prefix under /opt/hermes/tools (not on PATH) and npm 12 blocks
# install scripts unless allowed; Claude Code's postinstall fetches the native binary.
RUN npm install -g --prefix /usr/local --allow-scripts=@anthropic-ai/claude-code @anthropic-ai/claude-code \
    && claude --version
# DirectSDK provider plugin, tracked from upstream main on every (weekly) rebuild.
RUN git clone -q --depth 1 --filter=blob:none --sparse https://github.com/NousResearch/hermes-official-plugins /tmp/hop \
    && git -C /tmp/hop sparse-checkout set claude-subscription-directsdk \
    && mkdir -p /opt/plugins && mv /tmp/hop/claude-subscription-directsdk /opt/plugins/claude-subscription-directsdk-experimental \
    && rm -rf /tmp/hop
# Unattended "boat" profile (SOUL.md + config.yaml); agent-setup installs it on first agent run.
COPY profiles /opt/profiles
COPY agent-setup lane trace-export /usr/local/bin/
RUN chmod +x /usr/local/bin/agent-setup /usr/local/bin/lane /usr/local/bin/trace-export
# Commit authorship: git reads these env vars for any user, before ~/.gitconfig, so commits made in a
# plain container, a lane or a Boat box all count as kvnloo (ID-prefixed noreply, GitHub links it).
# Boat injects the same values at runtime; override with -e for another author.
ENV GIT_AUTHOR_NAME="Kevin Rajan" GIT_COMMITTER_NAME="Kevin Rajan" \
    GIT_AUTHOR_EMAIL="7121943+kvnloo@users.noreply.github.com" GIT_COMMITTER_EMAIL="7121943+kvnloo@users.noreply.github.com"
LABEL org.opencontainers.image.source=https://github.com/kvnloo/agent-images
