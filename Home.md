**Handlebreaks** is a Plex encoding automation: it converts movies and TV episodes in a Plex library from H.264 (and other older codecs) to H.265/HEVC with HandBrakeCLI, semi-automatically: you decide which files get encoded; the tool finds candidates, queues them, encodes them in the background, and only replaces an original when you say so (keeping it as a backup by default).

![Files page: the library as a folder tree with the optimized share per folder, codec, resolution, bitrate and status per file, and files selected for queueing](https://raw.githubusercontent.com/madotha/handlebreaks/main/docs/screenshot-files.png)

This wiki is the detailed documentation of Handlebreaks. The [README](https://github.com/madotha/handlebreaks#readme) has the quick start and the overview. The wiki always describes the **latest release**; see the [changelog](https://github.com/madotha/handlebreaks/blob/main/CHANGELOG.md) for what changed in which version.

## How it works

1. **Scan** the library: one or more [shares](Shares) (library folders, e.g. on different NAS shares), each with a name and its own HandBrake preset. Each video is read with ffprobe (codec, resolution, duration, bitrate) and sorted; the files still worth encoding are **offered**. See [Scanning](Scanning).
2. **Choose** which files to encode: tick them on the web UI's Files page, or pass their numbers to `encoding.py queue`. Either way a batch file is written into `queue/`.
3. **Encode**: a worker picks up the batch and runs HandBrakeCLI with the preset chosen when queueing, or else the share's preset, or else the default preset (see [Presets](Presets)). It writes to `<output>/.inprogress/` first and moves the file to the output folder only when the encode succeeded.
4. **Review** the finished files in the output folder. Until you act, they show as "awaiting review". **Replace…** in the web UI moves an encode into the library in place of its original (keeping or deleting the original) and refreshes Plex; see [Replacing originals](Replacing-Originals).

Scans can also update an Obsidian note with the to-do list. Steps 1 and 2 can be automated, e.g. with a scheduled task that scans regularly and asks for your selection.

## Pages

**Setup**
- [Choose a setup](Choose-a-Setup): native on macOS, Docker, or both, or [let an AI coding agent set it up](Choose-a-Setup#set-it-up-with-an-ai-coding-agent)
- [Performance](Performance): encoding speed natively and in Docker, with measurements
- [Setup A: native on macOS](Setup-A-Native-macOS)
- [Setup B: Docker](Setup-B-Docker)
- [Setup C: Docker + native encoding on a Mac](Setup-C-Docker-and-Native-Encoding)
- [Mounting the library](Mounting-the-Library), including autofs for NFS

**Using it**
- [Web UI](Web-UI): Files, Status, Stats, Presets and Settings pages, notifications
- [Command line](Command-Line)
- [Scanning](Scanning): how files are sorted, single shares, automatic rescans
- [Replacing originals](Replacing-Originals), including connecting Plex
- [Restarts and offline shares](Restarts-and-Offline-Shares)
- [API](API): tokens, scopes, endpoints, Homepage dashboard

**Reference**
- [Configuration](Configuration): every `config.env` key and environment variable
- [Shares](Shares)
- [Presets](Presets)
- [Files and data](Files-and-Data)

**Maintenance**
- [Updating](Updating), including updating from versions 1.x and 2.x
- [Security](Security)
- [Troubleshooting](Troubleshooting)
- [Uninstalling](Uninstalling)
