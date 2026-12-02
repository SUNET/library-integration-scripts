# Kestra image: adding a plugin

The `kestra/Dockerfile` file is a slim version that only contains shell plugin. Plugin auto-install is off, so a flow using a plugin that is not in the image is rejected (`Invalid type: ...`).


## Procedure

Set these for the plugin you want (`go` as example):

```bash
KESTRA=2.0.14                 # version in the Dockerfile's FROM line
GROUP=io.kestra.plugin        # groupId
ARTIFACT=plugin-script-go     # artifactId
```

**1. Find the plugin and its compatible version**

```bash
# all plugins compatible with our Kestra version
curl -s https://api.kestra.io/v1/plugins/artifacts/core-compatibility/$KESTRA | jq -r '.[] | "\(.groupId):\(.artifactId)"'

# newest compatible version of one plugin
VERSION=$(curl -s https://api.kestra.io/v1/plugins/artifacts/core-compatibility/$KESTRA \
  | jq -r --arg a "$ARTIFACT" '.[] | select(.artifactId==$a) | .versions[0]'); echo $VERSION
```

**2. Get the checksum**

```bash
URL="https://repo1.maven.org/maven2/${GROUP//./\/}/$ARTIFACT/$VERSION/$ARTIFACT-$VERSION.jar"
curl -sfo plugin.jar "$URL"
sha256sum plugin.jar                                   # → SHA256 for the Dockerfile
sha1sum plugin.jar; curl -s "$URL.sha1"; echo          # must be equal (download is intact)
rm plugin.jar
```

**3. Add it to `kestra/Dockerfile`**

```dockerfile
ARG PLUGIN_SCRIPT_GO_VERSION=<VERSION>
ARG PLUGIN_SCRIPT_GO_SHA256=<SHA256>
```

In the `RUN` step, add the coordinate to `kestra plugins install` and a checksum line:

```dockerfile
        "io.kestra.plugin:plugin-script-go:${PLUGIN_SCRIPT_GO_VERSION}" \
...
        "${PLUGIN_SCRIPT_GO_SHA256}" "io_kestra_plugin__plugin-script-go__$(echo "${PLUGIN_SCRIPT_GO_VERSION}" | tr . _).jar" \
```

File name installed in `/app/plugins`: `<groupId with . → _>__<artifactId>__<version with . → _>.jar`.

**4. Build and check**

```bash
docker build -f kestra/Dockerfile -t kestra-slim-shell:test kestra/      # fails if a checksum is wrong
docker run --rm --entrypoint sh kestra-slim-shell:test -c 'ls /app/plugins'
```

**5. Test the flows** with `workflows/docker-compose-test.yaml` (using the test image), then:

```bash
docker compose -f docker-compose-test.yaml logs deploy-flows             # every file: OK
```

## Rules

- **Pin everything:** exact version + SHA256, never `LATEST`.
- **New Kestra version (`FROM`):** redo steps 1–2 for every plugin.
- **Release tag:** the `build-kestra` CI job tags the image `v<kestra>-shell-<shell version>` only. When adding other plugins, extend that tag, or the release overwrites an existing tag with different content.
