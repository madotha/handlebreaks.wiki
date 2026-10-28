Check the [changelog](https://github.com/madotha/handlebreaks/blob/main/CHANGELOG.md) for what changed, and the sections below for releases that need manual steps. Your data (`config.env`, `encoding.db`, presets, queue, logs) is kept; database and config changes are migrated automatically on the first run.

## Native (Setup A)

```bash
cd ~/scripts/encoding
git pull
.venv/bin/pip install -r requirements.txt                       # if you use the web UI
launchctl kickstart -k gui/$(id -u)/local.plex-encoding-web     # restart the web UI
```

The worker picks up the new `encode.sh` with its next run. If a release changed the plist templates (the changelog says so), install them again as in [Setup A, step 7](Setup-A-Native-macOS#7-start-the-background-services), after `launchctl bootout gui/$(id -u)/local.plex-encoding` (and `…-web`).

## Docker (Setups B and C)

```bash
cd plex-encoding-automation
git pull
docker compose up -d --build       # Setup C: docker compose -f docker-compose.yml -f docker-compose.hybrid.yml up -d --build
```

In Setup C, also update the native installation as above, since the Mac's worker runs from it.

## Updating from version 2.x

Version 3 replaces the movie/TV show folders with shares and adds the preset store. The update is automatic: on the first run (any `encoding.py` command, or opening the web UI):

- `MOVIES_DIR`, `MOVIES_DIR_2`, …, `SHOWS_DIR`, `SHOWS_DIR_2`, … become `SHARE_1`, `SHARE_2`, … in that order, named after their folders. The old lines are commented out, and the previous file is kept as `config.env.v2.bak`.
- The preset from `PRESET_FILE`/`PRESET_NAME` is imported into the preset store and becomes `DEFAULT_PRESET`.
- All stored data moves to the new share keys: skipped files, results, the last numbered list, the file inventory (no new ffprobe pass needed), and batches still waiting in the queue.

Two things to do by hand: run `encoding.py` once (or open the web UI) before the native worker picks up a new batch (it waits and logs a hint until then), and in Docker replace `HOST_MOVIES_DIR`/`HOST_SHOWS_DIR` in `.env` with `HOST_MEDIA_DIR` (the folder that contains your shares), then adjust the container paths of the shares under **Settings → Library**.

## Updating from version 1.x

1. Let the queue run empty first (`queue/` and `processing/` contain no batch files). Batches from 1.x use the old German key prefixes, which the new worker no longer accepts.
2. Create `config.env` from `config.example.env` and set your library folders as shares (`SHARE_1`, …; they used to be in `encoding.py` and `encode.sh`).
3. On the first run, `state.json` is imported into `encoding.db` automatically and renamed to `state.json.migrated`. Your skipped files, legacy baseline and last list are kept, and old entries in `logs/results.tsv` are imported too.
4. Scripts that call the tool need two changes: `queue alle` is now `queue all`, and `scan --json` uses English field names (`offer`, `queued`, `awaiting_review`, …).
5. The launchd agent is now named `local.plex-encoding`. Remove the old one and install the new one as in [Setup A, step 7](Setup-A-Native-macOS#7-start-the-background-services):
   ```bash
   launchctl bootout gui/$(id -u)/<old label>
   rm ~/Library/LaunchAgents/<old plist file>
   ```
