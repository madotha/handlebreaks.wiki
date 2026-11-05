Everything runs in one container: web UI, scans and encoding (HandBrakeCLI 1.11 for Linux). The image is prebuilt for Intel and ARM (Apple silicon) and published with every release as `ghcr.io/madotha/handlebreaks`, so nothing needs to be built. The [Quick start](https://github.com/madotha/handlebreaks#quick-start-docker) in the README is a short version of this page.

## Requirements

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) for Mac (or Docker Engine with Compose on Linux, not documented yet)
- The library mounted on the Mac (see [Mounting the library](Mounting-the-Library))
- Docker Desktop must be allowed to read the library and the output folder. `/Users` and `/Volumes` are shared by default; check under Settings → Resources → File sharing.
- Under Settings → Resources, give Docker enough CPUs and memory. Encoding only uses what Docker Desktop allows.

## 1. Get the two files and configure the paths

```bash
mkdir handlebreaks && cd handlebreaks
curl -fsSLO https://raw.githubusercontent.com/madotha/handlebreaks/main/docker-compose.yml
curl -fsSL -o .env https://raw.githubusercontent.com/madotha/handlebreaks/main/.env.example
open -e .env
```

(A clone of the repository works the same way: `git clone https://github.com/madotha/handlebreaks.git`, then `cp .env.example .env` in it.)

`.env` tells Docker which folders on the Mac to mount into the container:

| `.env` key | Mac folder | Path in the container |
|---|---|---|
| `HOST_MEDIA_DIR` | The folder that contains your shares (mounted read-only), e.g. `/Volumes/Media` | `/media` |
| `HOST_ENCODED_DIR` | Output folder | `/encoded` |
| `HOST_NOTE_DIR` | Optional: Obsidian folder | `/notes` |
| `WEB_PORT` | Optional: port on the Mac, default `7979` | `7979` |
| `WEB_BIND` | Optional: who can reach the web UI. `127.0.0.1` (default) = only this Mac; `0.0.0.0` = every device in your network, at `http://<the Mac's IP>:7979` (plain http, not https), so use a strong password; see [Security](Security). | – |
| `HANDLEBREAKS_TAG` | Optional: image version. `4` (default) follows every 4.x release, `latest` every release including new major versions, or a fixed version such as `4.0.0` | – |
| `TZ` | Optional: time zone of the container, e.g. `Europe/Zurich` (default `UTC`). Affects logs and stored times; the web UI always shows times in your browser's time zone. | – |

Shares inside `HOST_MEDIA_DIR` are available in the container as `/media/<folder>`. A share somewhere else (another volume) needs its own mount in a `docker-compose.override.yml` next to `docker-compose.yml` (Docker Compose reads it automatically; it's gitignored):

```yaml
services:
  encoding:
    volumes:
      - /Volumes/Archive/Shows:/media/Archive:ro
```

Then add the share under **Settings → Shares & scans** with the container path (here `/media/Archive`) after the `:`, and restart with `docker compose up -d`.

## 2. Start

```bash
docker compose up -d
```

The first start downloads the image.

On first start the container creates `config.env` in its data volume, with two example shares (`/media/Movies` and `/media/Shows`), and imports the bundled preset as the default. Adjust the shares to your folders under **Settings → Shares & scans**.

## 3. Open the web UI

Open <http://127.0.0.1:7979>. The first visit asks you to create the account: get the setup code with

```bash
docker compose logs encoding | grep "setup code"
```

and choose a user name and password (see [Signing in](Web-UI#signing-in)). Under **Settings**, check that each folder has a green ✓. Then click **Scan now**.

## 4. Queue files

On the **Files** page, tick the files you want to encode, or tick a folder to select everything in it (e.g. a whole season), then click **Queue for encoding**. Any file can be queued this way, including files the scan didn't offer.

The same works on the command line, using the numbers from the last scan:

```bash
docker compose exec encoding python3 encoding.py scan
docker compose exec encoding python3 encoding.py queue 1,3,5-8
```

The container is named `handlebreaks` (`CONTAINER_NAME` in `.env` changes that, e.g. to run a second instance). The worker in the container checks the queue every 30 seconds and starts encoding. Progress appears on the **Status** page.

## 5. Allow replacing (optional)

The library is mounted read-only. To let **Replace…** put encodes into the library in place of the originals, remove `:ro` from the `/media` line in `docker-compose.yml` (or set it in a `docker-compose.override.yml`) and restart. Otherwise, move the finished files yourself. See [Replacing originals](Replacing-Originals).

## Building the image yourself (optional)

To run local changes, build the image from a clone of the repository instead of pulling it, with `docker-compose.build.yml` added to the compose files:

```bash
docker compose -f docker-compose.yml -f docker-compose.build.yml up -d --build
```

The first build compiles HandBrakeCLI from HandBrake's source and takes a while (roughly 15–40 minutes); later builds reuse it until the HandBrake version in the `Dockerfile` changes.

## Hardening

The container runs as a normal user (UID 1000) with a read-only system: only its volumes and `/tmp` are writable, all Linux capabilities are dropped and it can't gain new privileges (`read_only`, `cap_drop`, `no-new-privileges` in `docker-compose.yml`). Stopping or updating the container puts an encode in progress back into the queue first, see [Restarts and offline shares](Restarts-and-Offline-Shares).

## Useful Docker commands

```bash
docker ps                                            # the container is named handlebreaks
docker compose logs -f                               # container output
docker compose exec encoding zsh status.sh           # live progress in the terminal
docker compose exec encoding cat /data/logs/encode.log   # worker log
docker compose down                                  # stop (data volume stays)
docker compose pull && docker compose up -d          # update to the latest release
```
