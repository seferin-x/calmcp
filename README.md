# calmcp

calmcp is an MCP server for CAL models. CAL is a text language for
describing software architecture. A CAL model is a set of `.cal` files.
calmcp loads a model and gives AI agents and other MCP clients tools to read
and change it. Every change is checked before it is written.

The calmcp container image also serves CalVis. CalVis is a web app that
shows the model in a browser and lets you edit it. The calagent container
image runs the agent behind the CalVis Chat pane, with a model you choose.

This repository holds what you need to run the image: the Docker Compose
files, a guide, and the releases. The source code is in a private
repository. Each release here is made automatically when calmcp is released.

This version: **0.7.0**. Images: `ghcr.io/seferin-x/calmcp:0.7.0`
and `ghcr.io/seferin-x/calagent:0.7.0`.

## Before you start

You need:

- Docker with the Compose plugin, Compose v2.23 or newer.
- Read access to the images. The image packages `ghcr.io/seferin-x/calmcp`
  and `ghcr.io/seferin-x/calagent` are private. Ask the owner to give your
  GitHub account read access to both.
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

2. Copy `.env.example` to `.env`. Every value in it is optional. To use the
   Chat pane, set the model now (see [Chat with an
   agent](#chat-with-an-agent)); you can also do it later. Do not commit
   `.env` to version control.

   ```bash
   cp .env.example .env
   ```

3. Start calmcp and calagent:

   ```bash
   docker compose up -d
   ```

   After about 20 seconds, `docker compose ps` shows both services as
   `healthy`. On first start calmcp generates its bearer token, the token
   calagent requires, the NATS seed and its certificate in the volume.

4. Print the token:

   ```bash
   docker compose exec calmcp /calmcp --print-auth-token
   ```

5. Open `https://localhost:8443` in a browser. The browser warns that the
   certificate is not trusted, because calmcp made it itself. Compare the
   SHA-256 fingerprint in the warning with the one in the log, then accept
   the warning:

   ```bash
   docker compose logs calmcp
   ```

   One log line reads `serving HTTPS with a self-signed certificate
   /data/.calmcp/tls/cert.pem (SHA-256 <fingerprint>)`. CalVis shows a
   saved server named **This server**. Open **Saved servers…**, enter the
   token in that entry, select it and click **Connect**.

MCP clients connect to `https://localhost:8443/mcp` with the header
`Authorization: Bearer <token>`.

The model is kept in a Docker volume named `<directory>_caldata`.
`docker compose down` keeps the volume. `docker compose down -v` deletes it
and the model in it.

## Chat with an agent

The CalVis Chat pane talks to calagent through calmcp. Only calmcp's port
8443 is published; calagent and NATS are reachable only between the two
containers.

1. Set the model in `.env`:

   | Variable | Meaning |
   |---|---|
   | `CALAGENT_PROVIDER` | `openai` (default) or `anthropic`. Any OpenAI-compatible server, such as a local one, uses `openai` with `CALAGENT_BASE_URL` |
   | `CALAGENT_MODEL` | Model name, for example `gpt-4o-mini`. Empty: calagent runs with no model |
   | `CALAGENT_BASE_URL` | API base URL of the model server. Empty uses the provider's default. A server on the Docker host is `http://host.docker.internal:<port>/v1` |
   | `CALAGENT_API_KEY` | API key of the model server. Empty sends none |

   The model server receives the text of each chat and the parts of the
   model the agent reads. Choose a server you trust with that data.

2. Run `docker compose up -d` again. Compose recreates calagent with the
   new settings.

3. In CalVis, open the Chat pane and pick the agent `calagent` and the role
   `assistant`. The agent proposes each change to the model; nothing is
   written until you confirm the proposal.

## Files

| File | What it is |
|---|---|
| `compose.yaml` | Runs calmcp with an embedded NATS store and CalVis on port 8443, and calagent |
| `.env.example` | The settings, all optional. Copy it to `.env` |
| `docs/run-calmcp-in-docker.md` | The full guide: data sources, certificates, a reverse proxy, operations |

In both files of a release, the images are pinned to that release, for
example `ghcr.io/seferin-x/calmcp:0.7.0`. `CALMCP_IMAGE` and
`CALAGENT_IMAGE` in `.env` choose the images.

## Image tags

Both images are built for `linux/amd64` and `linux/arm64`, with the same
tags.

| Tag | Image |
|---|---|
| `<version>`, for example `0.7.0` | That release |
| `<major>.<minor>` | The newest release of that minor version |
| `latest` | The newest release |
| `edge` | The newest development build; not a release |
| `sha-<commit>` | The image built from one source commit |

Use a version tag for anything long-lived. The releases of this repository
use the same version numbers as the images, with a `v` in front: release
`v0.7.0` runs image `0.7.0`.

## Upgrade

1. Download the `compose.yaml` of the new release. Keep your `.env`.

   ```bash
   curl -fLO https://github.com/seferin-x/calmcp/releases/latest/download/compose.yaml
   ```

2. In `.env`, set `CALMCP_IMAGE` and `CALAGENT_IMAGE` to the new images,
   for example `CALMCP_IMAGE=ghcr.io/seferin-x/calmcp:<version>` and
   `CALAGENT_IMAGE=ghcr.io/seferin-x/calagent:<version>`.

3. Pull the images and recreate the containers. The volume and the model in
   it are kept.

   ```bash
   docker compose pull && docker compose up -d
   ```

Upgrading from a release without calagent: a `CALMCP_AUTH_TOKEN` already in
`.env` keeps working, and calmcp writes it to the token file calagent reads.
The browser asks once to accept a new certificate fingerprint, because
calmcp adds the name `calmcp` to its self-signed certificate. Copy the
`CALAGENT_*` lines of the new `.env.example` into your `.env`
(`curl -fL -o .env.example https://github.com/seferin-x/calmcp/releases/latest/download/env.example`)
to set a model and the calagent image.

## More

[Run calmcp and CalVis in Docker](docs/run-calmcp-in-docker.md) covers the
other data sources, your own certificate, a reverse proxy and operations.
