| Problem | Check |
|---|---|
| `config.env is missing` | Create it: `cp config.example.env config.env` |
| `Movies, Shows not reachable. Is the NAS mounted?` (share names) | Is the share mounted? Do the paths in `config.env` (or `.env` for Docker) match? |
| Banner "Not reachable" in the web UI, or the worker logs `Library or output folder went offline` | Mount the share again; the worker continues on its own. In Docker, restart the container if the banner stays, see [Restarts and offline shares](Restarts-and-Offline-Shares) |
| Worker logs `Library not reachable` although the share is mounted | macOS privacy permissions for launchd jobs, see [Setup A, step 8](Setup-A-Native-macOS#8-allow-access) |
| `HandBrakeCLI not found` | Install HandBrakeCLI (not just the app) to `/opt/homebrew/bin` or `/usr/local/bin` |
| Codec and bitrate stay empty | Install ffmpeg (`brew install ffmpeg`), then scan again |
| An encode failed | `logs/fail-<date>.log` contains HandBrake's log |
| Docker: folders show ✗ in the settings | Paths in `.env` and Docker Desktop file sharing |
| `A scan is already running.` | Wait for the other scan (web UI or terminal) to finish |
| A preset setting is marked "ignored by the worker" | The encoding HandBrakeCLI is older than the HandBrake that made the preset, see [Presets](Presets#compatibility-with-handbrakecli) |
| Plex still shows the old codec after a replace | Check **Settings → Plex**; without a connection, analyze the item in Plex by hand, see [Replacing originals](Replacing-Originals#plex) |

Logs: `logs/encode.log` (worker), `logs/launchd.log` and `logs/webui.log` (native launchd agents), `docker compose logs -f` (Docker). See [Files and data](Files-and-Data).
