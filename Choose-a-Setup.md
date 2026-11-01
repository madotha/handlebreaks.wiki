| | A: native on macOS | B: Docker | C: Docker + native encoding |
|---|---|---|---|
| Runs on | macOS | macOS (Docker Desktop) | macOS (Docker Desktop) |
| Encoding | HandBrakeCLI on the Mac, all CPU cores, Apple AAC | HandBrakeCLI 1.11 (Linux, built from HandBrake's official source) in Docker's VM, AAC via `av_aac`, limited to the CPUs Docker Desktop may use; on an M1 about a third slower than native ([measurements](Performance)) | Native, like A |
| Web UI, scan | On the Mac (Python venv) | In the container | In the container |
| Install effort | Homebrew packages, Python venv, launchd agents | Docker Desktop and two config files | Both A and B |

If you're unsure, use **B** to try it out (the [Quick start](https://github.com/madotha/handlebreaks#quick-start-docker) in the README is a short version of it), or **A** for the fastest encoding (see [Performance](Performance) for how much faster). **C** gives you the web UI without installing Python packages on the Mac while keeping native encoding speed. Other operating systems aren't documented yet; Linux with Docker Engine should work like B.

- [Setup A: native on macOS](Setup-A-Native-macOS)
- [Setup B: Docker](Setup-B-Docker)
- [Setup C: Docker + native encoding on a Mac](Setup-C-Docker-and-Native-Encoding)

## What's in the repository

| File | Purpose |
|---|---|
| `encoding.py` | Command line: scan, queue, skip, status. Stores its data in SQLite (`encoding.db`). |
| `encode.sh` | Worker: encodes everything in `queue/` with HandBrakeCLI |
| `webui.py`, `templates/`, `static/` | Web UI on port 7979 |
| `config.example.env` | Template for `config.env`, the local settings |
| `plex.py` | Plex integration: analyze an item or scan a folder after a replace |
| `presets.py` | Preset store and what the installed HandBrakeCLI supports (used by the CLI and the web UI) |
| `preset_tips.py` | The descriptions the preset editor shows for each setting and each choice |
| `preset.json` | Bundled HandBrake preset (x265, RF 22, MKV, AAC 5.1), imported as the first preset on first run |
| `local.plex-encoding.plist` | launchd agent (macOS) that starts `encode.sh` when a batch appears in `queue/` |
| `local.plex-encoding-web.plist` | launchd agent (macOS) that keeps the web UI running |
| `status.sh` | Live progress view in the terminal |
| `Dockerfile`, `docker-compose.yml`, `docker-compose.hybrid.yml`, `.env.example`, `docker-entrypoint.sh` | Docker setup |
