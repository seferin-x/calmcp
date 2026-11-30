# Run calmcp and CalVis in Docker

The `calmcp` container image runs calmcp with the CalVis web app embedded.
It serves HTTPS on port 8443 and keeps its data in the `/data` volume.

Users who do not have the source get the image, the Compose files and this
page from the public distribution repository
[seferin-x/calmcp](https://github.com/seferin-x/calmcp). Each calmcp release
(a `v*` tag without a pre-release suffix) updates it and makes a GitHub
release there with `compose.yaml` and `.env.example` attached.

## Quick start with Docker Compose

This is the shortest way to run calmcp with embedded NATS and CalVis from
the published image. In the files of a release, the image is pinned to that
release, for example `ghcr.io/seferin-x/calmcp:0.6.0`.

1. Make a directory and download the two files of the newest release into
   it:

   ```bash
   mkdir calmcp && cd calmcp
   curl -fLO https://github.com/seferin-x/calmcp/releases/latest/download/compose.yaml
   curl -fL -o .env.example https://github.com/seferin-x/calmcp/releases/latest/download/env.example
   ```

2. Copy `.env.example` to `.env`, then put a token after
   `CALMCP_AUTH_TOKEN=` in `.env`. `openssl rand -hex 24` prints one.

   ```bash
   cp .env.example .env
   openssl rand -hex 24
   ```

   Without a token, `docker compose` stops with the message
   `CALMCP_AUTH_TOKEN is not set. Copy .env.example to .env and set
   CALMCP_AUTH_TOKEN`. No token is stored in `compose.yaml`; keep `.env`
   out of version control.

3. The image package is private. Log in to `ghcr.io` once per machine, as
   described in [Pull a published image](#pull-a-published-image).

4. Start calmcp:

   ```bash
   docker compose up -d
   ```

   After about 20 seconds, `docker compose ps` shows the service as
   `healthy`. `docker compose logs calmcp` shows the certificate
   fingerprint, as in step 2 of the [docker run quick
   start](#quick-start-with-docker-run-disk-mode).

5. Open `https://localhost:8443`, accept the certificate warning, and enter
   the token in the **This server** entry under **Saved servers…**. Select
   that entry and click **Connect**.

The model is kept in the volume `<project>_caldata`, where the project is
the directory name. `docker compose down` keeps the volume;
`docker compose down -v` deletes it. To upgrade, download the
`compose.yaml` of the new release, set `CALMCP_IMAGE` in `.env` to the new
image, then run `docker compose pull && docker compose up -d`.

## Pull a published image

Published images are on the GitHub container registry as
`ghcr.io/seferin-x/calmcp`, for `linux/amd64` and `linux/arm64`. Pull one
instead of building:

```bash
docker pull ghcr.io/seferin-x/calmcp:<tag>
```

| Tag | Image |
|---|---|
| `latest` | The newest release (a `v*` tag without a pre-release suffix) |
| `<version>`, for example `0.6.0` | That release |
| `<major>.<minor>`, for example `0.6` | The newest release of that minor version |
| `edge` | The newest commit on `main`; not a release |
| `sha-<commit>`, for example `sha-d3d83cb` | The image built from that commit (short hash) |

For anything long-lived, pin the image by digest so it never changes under
you: `docker pull ghcr.io/seferin-x/calmcp@sha256:...`. Find the digest with
`docker buildx imagetools inspect ghcr.io/seferin-x/calmcp:<tag>`. In
`compose.yaml` the same reference goes in `CALMCP_IMAGE`.

The package is private. Its owner gives each user read access to it on
the package page. To pull, log in first with a GitHub personal access token
(classic) that has the `read:packages` scope:

```bash
echo "$GHCR_TOKEN" | docker login ghcr.io -u <github-user> --password-stdin
```

Docker keeps the login, so this is needed once per machine.

Each published image carries a build provenance attestation and an SBOM.
Read them with
`docker buildx imagetools inspect ghcr.io/seferin-x/calmcp:<tag> --format '{{ json .Provenance }}'`
(or `.SBOM`).

## Quick start with docker run (disk mode)

1. Start a container with a named volume and a bearer token:

   ```bash
   docker run -d --name calmcp \
     -p 8443:8443 \
     -v caldata:/data \
     -e CALMCP_AUTH_TOKEN=change-me \
     -e CALMCP_BOOTSTRAP=true \
     ghcr.io/seferin-x/calmcp:0.6.1
   ```

   - `-v caldata:/data` holds the `.cal` files, the lock file and the
     self-signed certificate. See [volumes](#volumes).
   - `CALMCP_AUTH_TOKEN` is required because the container binds
     `0.0.0.0:8443`; without a token calmcp refuses to start. See
     [security](#security).
   - `CALMCP_BOOTSTRAP=true` creates starter `.cal` files when the volume is
     empty.

2. After about 20 seconds, `docker ps` shows the container as `healthy`.
   Read the certificate fingerprint from the logs:

   ```bash
   docker logs calmcp
   ```

   One line reads `serving HTTPS with a self-signed certificate
   /data/.calmcp/tls/cert.pem (SHA-256 <fingerprint>)`.

3. Open `https://localhost:8443` in a browser. The browser warns that the
   certificate is not trusted. Compare the SHA-256 fingerprint in the
   warning with the one in `docker logs`, then accept the warning. See
   [HTTPS](#https) to remove it.

4. CalVis loads and shows a saved server labelled **This server**, which is
   the origin that served the page. Open **Saved servers…**, type the token
   into the token field of that entry, select the entry (it fills the URL
   field) and click **Connect**. CalVis reads the model through `/mcp` and
   follows changes live.

## Choose a data source

calmcp fixes its storage mode at startup. The image defaults to disk mode
on `/data`.

### Disk volume (default)

The docker run quick start above is disk mode. The `.cal` files live in the volume at
`/data`.

### Embedded NATS

calmcp starts its own NATS broker and keeps the corpus in a JetStream store
under the repo path:

```bash
docker run -d --name calmcp \
  -p 8443:8443 \
  -v caldata:/data \
  -e CALMCP_MODE=nats \
  -e CALMCP_CORPUS=mycorpus \
  -e CALMCP_AUTH_TOKEN=change-me \
  ghcr.io/seferin-x/calmcp:0.6.1
```

The JetStream store is `/data/.calmcp/nats` on the same volume, so the
corpus survives container recreation. Without `CAL_NATS_NKEY` the broker
key is generated per start and only this calmcp can connect; that is fine
when nothing else connects. If other machines must connect, publish the
broker port and give the broker a seed file that the other services share:

```bash
docker run -d --name calmcp \
  -p 8443:8443 -p 4222:4222 \
  -v caldata:/data \
  -v calcreds:/creds:ro \
  -e CALMCP_MODE=nats \
  -e CALMCP_CORPUS=mycorpus \
  -e CALMCP_NATS_LISTEN=0.0.0.0:4222 \
  -e CAL_NATS_NKEY=/creds/user.nk \
  -e CALMCP_AUTH_TOKEN=change-me \
  ghcr.io/seferin-x/calmcp:0.6.1
```

Generate a seed with `calcli nats nkey gen`; the mounted file must have mode 0600
and be owned by uid 65532, the container user.

### External NATS

The corpus lives on a NATS server you run yourself:

```bash
docker run -d --name calmcp \
  -p 8443:8443 \
  -v calcreds:/creds:ro \
  -e CALMCP_NATS_URL=nats://nats.example.com:4222 \
  -e CALMCP_CORPUS=mycorpus \
  -e CAL_NATS_NKEY=/creds/user.nk \
  -e CALMCP_AUTH_TOKEN=change-me \
  ghcr.io/seferin-x/calmcp:0.6.1
```

`CALMCP_NATS_URL` selects NATS mode with an external broker. The
credential is `CAL_NATS_NKEY` (an NKey seed) or `CAL_NATS_CREDS` (a
credentials file), naming a mounted file with mode 0600 owned by uid 65532;
calmcp refuses a seed file readable by others. Persistence and broker
authentication belong to that server.

## Configuration

Every key in the calmcp config reference
has an environment variable. The precedence is flag, config file,
environment, built-in default.

Arguments after the image name are flags appended to the image defaults,
because the image sets its defaults through environment variables:

```bash
docker run -d --name calmcp \
  -p 8443:8443 \
  -v caldata:/data \
  -e CALMCP_AUTH_TOKEN=change-me \
  ghcr.io/seferin-x/calmcp:0.6.1 --mode=nats --corpus=mycorpus
```

A mounted YAML config file is selected with `CALMCP_CONFIG`:

```bash
docker run -d --name calmcp \
  -p 8443:8443 \
  -v caldata:/data \
  -v ./calmcp.yaml:/calmcp.yaml:ro \
  -e CALMCP_CONFIG=/calmcp.yaml \
  ghcr.io/seferin-x/calmcp:0.6.1
```

To run with Docker Compose, see
[Quick start with Docker Compose](#quick-start-with-docker-compose).

## HTTPS

The image always serves HTTPS on 8443 unless told otherwise.

### Default: a self-signed certificate

On first start calmcp creates a self-signed certificate in
`/data/.calmcp/tls` and reuses it after. It survives container recreation
because it is on the volume. A new container has a new hostname, but that
does not replace the certificate; only a change of `CALMCP_EXTERNAL_URL`
does. Delete the directory to force a new one:

```bash
docker run --rm -v caldata:/data busybox rm -rf /data/.calmcp/tls
```

Browsers warn about the certificate until it is trusted. Its SHA-256
fingerprint is in `docker logs`.

### Your own certificate

Mount a certificate and key read-only and name them:

```bash
docker run -d --name calmcp \
  -p 8443:8443 \
  -v caldata:/data \
  -v ./certs:/certs:ro \
  -e CALMCP_TLS_CERT=/certs/tls.crt \
  -e CALMCP_TLS_KEY=/certs/tls.key \
  -e CALMCP_AUTH_TOKEN=change-me \
  ghcr.io/seferin-x/calmcp:0.6.1
```

The key must be readable by uid 65532, the container user; on a
bind-mounted directory, `sudo chown 65532:65532 certs/tls.key` makes it so.

To make a certificate a browser trusts for a private host name, use
[mkcert](https://github.com/FiloSottile/mkcert). `mkcert -install` adds its
local root CA to the browser's trust store, and this command writes a
certificate for the host name:

```bash
mkcert -install
mkcert -cert-file certs/tls.crt -key-file certs/tls.key calmcp.test localhost 127.0.0.1
```

An internal CA works the same way if its root certificate is installed in
the browser.

The default self-signed certificate covers `localhost`, `127.0.0.1`, `::1`,
the host in `CALMCP_EXTERNAL_URL`, and the container hostname at the time it
was created. Set `CALMCP_EXTERNAL_URL` so the certificate names your host:

```bash
-e CALMCP_EXTERNAL_URL=https://calmcp.test:8443
```

### Behind a TLS reverse proxy

Terminate TLS in the proxy and give calmcp plain HTTP inside the network:

```bash
-e CALMCP_TLS_SELF_SIGNED=false
```

calmcp then logs a cleartext warning on start as a reminder that bearer
tokens cross that hop unencrypted.

### CalVis and the certificate

The CalVis service worker, which provides the offline cache, registers only
with a certificate the browser trusts; `make image-e2e` checks that it does. A CalVis page served over HTTPS
cannot connect to a calmcp on plain `http`; the browser blocks it as mixed
content. Serve both from the same HTTPS origin, or give the second calmcp a
trusted certificate too.

## Security

The token is required because the container binds `0.0.0.0:8443`: with no
token on a non-loopback bind, calmcp refuses to start. Environment values
are visible in `docker inspect calmcp`, so prefer a mounted config file for
the token in shared environments.

## Volumes

Named volumes work as is: the image's `/data` directory is owned by uid
65532, and a new named volume takes that owner. A bind-mounted host
directory must be writable by uid 65532:

```bash
sudo chown -R 65532:65532 ./caldata
```

or run the container as the directory owner:

```bash
docker run --user "$(id -u):$(id -g)" ...
```

## Operations

- The health check is built into the image; `docker ps` shows `healthy`
  about 20 seconds after start.
- Run one calmcp per volume. A second container on the same volume is
  refused with the lock message `calmcp already running: lock held by pid
  <pid> on <host>`. A running calmcp rewrites its lock every 10 seconds.
  A container restarted after a crash, or recreated after `docker rm -f`
  (which kills calmcp and leaves the lock behind), finds the old lock and
  watches it for about 12 seconds. If nobody rewrites it in that time,
  calmcp takes it over and logs `lock-reclaimed` with the old pid and host,
  so the new container starts about 12 seconds later than usual. If the
  lock is rewritten, another calmcp is still running on the volume and the
  new container is refused. A lock last rewritten more than 30 seconds ago
  is taken over at once.
- On Kubernetes, do not name the Service `calmcp`, or set
  `enableServiceLinks: false` on the pod. Kubernetes otherwise sets
  `CALMCP_PORT=tcp://<ip>:<port>` in the pod, which calmcp reads as its
  `port` setting and rejects at startup.
- Upgrade by pulling or building a new image and recreating the container:
  `docker rm -f calmcp`, then the `docker run` line again. A restart
  requested over NATS re-executes the same binary inside the container and
  cannot upgrade it.
- The chat console needs a calagent gateway and is unused in this image.
