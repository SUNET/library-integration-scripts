# Minimal Kestra image: core plugins (Schedule, Docker task runner, ...) + plugin-script-shell
# for io.kestra.plugin.scripts.shell.Commands.
#
# Build (from repository root):
#   docker build -f kestra/Dockerfile -t ghcr.io/sunet/kestra:v2.0.14-shell kestra/
#
# Upgrading:
#   1. Pick the new tag and its multi-arch digest:
#        curl -s https://hub.docker.com/v2/repositories/kestra/kestra/tags/<tag>-slim | jq -r .digest
#   2. Pick the newest plugin version compatible with that Kestra version:
#        curl -s https://api.kestra.io/v1/plugins/artifacts/core-compatibility/<X.Y.Z> \
#          | jq -r '.[] | select(.artifactId=="plugin-script-shell") | .versions[0]'
#   3. Get the plugin checksum:
#        curl -s https://repo1.maven.org/maven2/io/kestra/plugin/plugin-script-shell/<V>/plugin-script-shell-<V>.jar | sha256sum

# kestra/kestra:v2.0.14-slim (multi-arch index: linux/amd64, linux/arm64)
FROM docker.io/kestra/kestra:v2.0.14-slim@sha256:ec09b6c1aab667ef4687dbfb70ed3f9eafee237bf66dbd1cfff0524cf62a8b17

ARG PLUGIN_SCRIPT_SHELL_VERSION=1.18.9
ARG PLUGIN_SCRIPT_SHELL_SHA256=0c6e3a882d34429fc5afcabac9311bd43243639e370d000cbc3c84522bb8b24c

RUN /app/kestra plugins install "io.kestra.plugin:plugin-script-shell:${PLUGIN_SCRIPT_SHELL_VERSION}" \
    && jar="/app/plugins/io_kestra_plugin__plugin-script-shell__$(echo "${PLUGIN_SCRIPT_SHELL_VERSION}" | tr . _).jar" \
    && echo "${PLUGIN_SCRIPT_SHELL_SHA256}  ${jar}" | sha256sum -c -

LABEL org.opencontainers.image.title="kestra-slim-shell" \
      org.opencontainers.image.description="kestra/kestra:v2.0.14-slim + plugin-script-shell ${PLUGIN_SCRIPT_SHELL_VERSION}" \
      org.opencontainers.image.base.name="docker.io/kestra/kestra:v2.0.14-slim" \
      org.opencontainers.image.base.digest="sha256:ec09b6c1aab667ef4687dbfb70ed3f9eafee237bf66dbd1cfff0524cf62a8b17"
