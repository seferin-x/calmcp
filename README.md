# calmcp

calmcp is an MCP server for CAL models. CAL is a text language for
describing software architecture. A CAL model is a set of `.cal` files.
calmcp loads a model and gives AI agents and other MCP clients tools to read
and change it. Every change is checked before it is written.

The calmcp container image also serves CalVis. CalVis is a web app that
shows the model in a browser and lets you edit it.

This repository holds what you need to run the image: the Docker Compose
files, a guide, and the releases. The source code is in a private
repository. Each release here is made automatically when calmcp is released.

This version: **0.6.1**. Image: `ghcr.io/seferin-x/calmcp:0.6.1`.

## Before you start

You need:

- Docker with the Compose plugin.
- Read access to the image. The image package `ghcr.io/seferin-x/calmcp` is
  private. Ask the owner to give your GitHub account access to it.
- A GitHub personal access token (classic) with the `read:packages` scope.
  Create one under GitHub **Settings** > **Developer settings** >
  **Personal access tokens**.

Log in to the GitHub container registry with that token:

```bash
echo "$GHCR_TOKEN" | docker login ghcr.io -u <github-user> --password-stdin
```

Docker keeps the login, so you do this once per machine.

## Quick start

1. Make a directory and download the two files of the newest release:

   ```bash
   mkdir calmcp && cd calmcp
   curl -fLO https://github.com/seferin-x/calmcp/releases/latest/download/compose.yaml
   curl -fL -o .env.example https://github.com/seferin-x/calmcp/releases/latest/download/env.example
   ```

2. Copy `.env.example` to `.env` and create a token:

   ```bash
   cp .env.example .env
   openssl rand -hex 24
   ```

   Put the printed value after `CALMCP_AUTH_TOKEN=` in `.env`. Do not commit
   `.env` to version control. Without a token, `docker compose` stops with
   the message `CALMCP_AUTH_TOKEN is not set`.

3. Start calmcp:

   ```bash
   docker compose up -d
   ```

   After about 20 seconds, `docker compose ps` shows the service as
   `healthy`.

4. Open `https://localhost:8443` in a browser. The browser warns that the
   certificate is not trusted, because calmcp made it itself. Compare the
   SHA-256 fingerprint in the warning with the one in the log, then accept
   the warning:

   ```bash
   docker compose logs calmcp
   ```

   One log line reads `serving HTTPS with a self-signed certificate
   /data/.calmcp/tls/cert.pem (SHA-256 <fingerprint>)`.

5. CalVis shows a saved server named **This server**. Open
   **Saved servers…**, enter the token from `.env` in that entry, select it
   and click **Connect**.

MCP clients connect to `https://localhost:8443/mcp` with the header
`Authorization: Bearer <token>`.

The model is kept in a Docker volume named `<directory>_caldata`.
`docker compose down` keeps the volume. `docker compose down -v` deletes it
and the model in it.

## Files

| File | What it is |
|---|---|
| `compose.yaml` | Runs calmcp with an embedded NATS store and CalVis on port 8443 |
| `.env.example` | The settings. Copy it to `.env` and set `CALMCP_AUTH_TOKEN` |
| `docs/run-calmcp-in-docker.md` | The full guide: data sources, certificates, a reverse proxy, operations |

In both files of a release, the image is pinned to that release, for
example `ghcr.io/seferin-x/calmcp:0.6.1`. `CALMCP_IMAGE` in `.env`
chooses the image.

## Image tags

The image is built for `linux/amd64` and `linux/arm64`.

| Tag | Image |
|---|---|
| `<version>`, for example `0.6.1` | That release |
| `<major>.<minor>` | The newest release of that minor version |
| `latest` | The newest release |
| `edge` | The newest development build; not a release |
| `sha-<commit>` | The image built from one source commit |

Use a version tag for anything long-lived. The releases of this repository
use the same version numbers as the image, with a `v` in front: release
`v0.6.1` runs image `0.6.1`.

## Upgrade

1. Download the `compose.yaml` of the new release. Keep your `.env`.

   ```bash
   curl -fLO https://github.com/seferin-x/calmcp/releases/latest/download/compose.yaml
   ```

2. In `.env`, set `CALMCP_IMAGE` to the new image, for example
   `CALMCP_IMAGE=ghcr.io/seferin-x/calmcp:<version>`.

3. Pull the image and recreate the container. The volume and the model in
   it are kept.

   ```bash
   docker compose pull && docker compose up -d
   ```

## More

[Run calmcp and CalVis in Docker](docs/run-calmcp-in-docker.md) covers the
other data sources, your own certificate, a reverse proxy and operations.
