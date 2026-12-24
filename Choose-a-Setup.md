| | A: native on macOS | B: Docker | C: Docker + native encoding |
|---|---|---|---|
| Runs on | macOS | macOS (Docker Desktop) | macOS (Docker Desktop) |
| Encoding | HandBrakeCLI on the Mac, all CPU cores, Apple AAC | HandBrakeCLI 1.12 (Linux, built from HandBrake's official source) in Docker's VM, AAC via `av_aac`, limited to the CPUs Docker Desktop may use; on an M1 about a third slower than native ([measurements](Performance)) | Native, like A |
| Web UI, scan | On the Mac (Python venv) | In the container | In the container |
| Install effort | Homebrew packages, Python venv, launchd agents | Docker Desktop and two config files | Both A and B |

If you're unsure, use **B** to try it out (the [Quick start](https://github.com/madotha/handlebreaks#quick-start-docker) in the README is a short version of it), or **A** for the fastest encoding (see [Performance](Performance) for how much faster). **C** gives you the web UI without installing Python packages on the Mac while keeping native encoding speed. Other operating systems aren't documented yet; Linux with Docker Engine should work like B.

- [Setup A: native on macOS](Setup-A-Native-macOS)
- [Setup B: Docker](Setup-B-Docker)
- [Setup C: Docker + native encoding on a Mac](Setup-C-Docker-and-Native-Encoding)

## Set it up with an AI coding agent

If you use an AI coding agent that can run commands on your machine (e.g. Claude Code), you can let it do the setup. Start it in an empty folder and paste this prompt. It checks your system, recommends a setup and asks you for everything that depends on your environment before changing anything; it doesn't queue encodes or touch your library.

> Set up "Handlebreaks" (Plex encoding automation) from `https://github.com/madotha/handlebreaks.git` on this machine. Clone it, and clone its wiki (`https://github.com/madotha/handlebreaks.wiki.git`) next to it. Read the README.md and the wiki pages Choose-a-Setup, Mounting-the-Library, Configuration and the Setup page of the setup we choose, completely, and follow them; don't invent steps that aren't in them.
>
> Before you install or configure anything, check my system (operating system, CPU, free disk space, and whether Docker, Homebrew, Python 3.9+, HandBrakeCLI and ffmpeg are installed), then ask me, one topic at a time:
>
> 1. Which setup to use: A (native on macOS), B (Docker) or C (Docker + native encoding on a Mac). Recommend one based on what you found and explain why in one sentence.
> 2. Where my Plex library is: the mounted folder(s), and how they're mounted (e.g. SMB or NFS from a NAS). List the subfolders you find there and ask me which ones should become shares, with which display names, and whether any share needs a different preset.
> 3. The output folder for finished encodes. Check that it exists or can be created and tell me how much free space it has.
> 4. Optional settings: Obsidian notes folder, time zone, web UI port, automatic rescan interval, and whether to connect Plex (PLEX_URL). If I want Plex, tell me how to find my Plex token, but let me enter it myself under Settings → Plex in the web UI. Never print, log or repeat the token.
>
> Then install the missing requirements for the chosen setup (ask before installing anything), create `.env` and/or `config.env` from the templates with my answers, start the tool, and verify it: the web UI opens, every folder under Settings shows a green check mark, and a first scan starts. The web UI first asks for an account: show me where the setup code is, but let me choose and enter the user name and password myself, and never print, log or repeat the password. Don't queue encodes, replace files or change anything in my library; show me how to do that myself instead. Finish with a short summary: what you set up, where the config files are, and how to stop, update and uninstall it.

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
