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
cd handlebreaks                    # the folder with docker-compose.yml and .env
docker compose pull
docker compose up -d
```

Setup C: first update the native installation as above (`git pull`, since the Mac's worker runs from it and the compose files live there), then the same two commands with `-f docker-compose.yml -f docker-compose.hybrid.yml`. If you build the image yourself (`docker-compose.build.yml`), `git pull` and `up -d --build` with that file instead.

Releases are published as images for every version. `HANDLEBREAKS_TAG` in `.env` chooses which one: `4` (the default) follows every 4.x release, so a new major version, which may need manual steps, never arrives with `pull` alone.

Between releases, the newest release's image is checked weekly and rebuilt under the same version when its Debian packages (such as FFmpeg), Python or the Python packages have updates. The changelog doesn't list these rebuilds, so run the two commands now and then even without a new release.

## Updating to version 4.14.0

The web UI has a new design. There is nothing to do by hand; your data and settings stay.

- Reload pages that are still open from the version before. (From 4.15.0 on, open pages say so themselves after an update.)
- Columns you set yourself are adapted to the new lists. If a width doesn't fit any more, it goes back to automatic; drag it again.
- [Web UI](Web-UI) describes the new pages.

## Updating to version 4.0

Version 4.0 adds a login to the web UI. Nothing else needs doing and your data stays; after the update the web UI asks you once to create the account:

1. Update. **Native (Setup A):** as above. **Docker:** a major version doesn't arrive with `pull` alone, so first get the new `docker-compose.yml`, whose default image tag is now `4`, and remove `HANDLEBREAKS_TAG=3` from `.env` if you set it:
   ```bash
   curl -fsSLO https://raw.githubusercontent.com/madotha/handlebreaks/main/docker-compose.yml   # Setup B (the quick start); a clone: git pull
   docker compose pull                                   # Setup C: git pull in the native folder, then both commands
   docker compose up -d                                  #   with -f docker-compose.yml -f docker-compose.hybrid.yml
   ```
   If you changed `docker-compose.yml` itself, keep your changes in a `docker-compose.override.yml` instead, or just change the tag in the `image:` line to `4`.
2. Open the web UI. It shows **Create the account** and asks for the setup code. Get it with `docker compose logs encoding | grep "setup code"` (Setup C: with `-f docker-compose.yml -f docker-compose.hybrid.yml`), natively from `logs/webui.log`, or from the file `.setup-code` in the data folder.
3. Choose a user name and password. Every other browser and the installed app ask for them once.

On a headless setup, or to script it: `docker compose exec encoding python3 webui.py --set-password --user NAME` creates the account without the setup code. See [Signing in](Web-UI#signing-in).

## Updating to version 3.21

Docker installs now use the prebuilt image `ghcr.io/madotha/handlebreaks` instead of building it themselves. In the folder you cloned into (Setup B), or the native install folder (Setup C):

```bash
git pull                                              # brings the new docker-compose.yml
docker compose pull                                   # Setup C: with -f docker-compose.yml -f docker-compose.hybrid.yml
docker compose up -d                                  # the same
docker image rm handlebreaks                          # optional: the image built by older versions
```

Your data stays: the volumes keep their names as long as you run the commands in the same folder. From now on, updating is `docker compose pull` and `docker compose up -d`; `git pull` is only needed for Setup C's native side or when you build the image yourself. If you changed `docker-compose.yml` itself, move your changes into a `docker-compose.override.yml` first, so `git pull` doesn't conflict.

## Updating to version 3.9

Only Setup A and C (the Mac's worker): install the worker's plist again, so launchd also starts the worker at login and when a batch was left in `processing/` (after a crash or restart). Until then, everything keeps working as before. Do it while nothing is encoding (or use **Stop all** first and **Resume** afterwards), because removing the agent stops a running encode:

```bash
cd ~/scripts/encoding                                  # your install folder
launchctl bootout gui/$(id -u)/local.plex-encoding
sed "s|/Users/YOUR_USER/scripts/encoding|$PWD|g" local.plex-encoding.plist \
  > ~/Library/LaunchAgents/local.plex-encoding.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.plex-encoding.plist
```

The results of replace jobs move from `replace/done/` to `replace-done/` on their own at the first start. In Setup C, update the native installation and rebuild the container together, so both use the new folder.

## Updating to version 3.7

The Docker image and container are now named `handlebreaks` (before: `plex-encoding-automation` and `<folder>-encoding-1`). `docker compose` commands stay the same; only scripts that call `docker exec` with the old container name need the new one. After `docker compose up -d --build`, the old image can be removed with `docker image rm plex-encoding-automation`. The folder you cloned into can keep its name: Docker names its volumes after it, so renaming the folder means moving the volumes too (see below).

### Renaming the install folder (optional)

New installs clone into `handlebreaks`. To rename an older `plex-encoding-automation` folder, move the Docker volumes with it, or the container starts with empty ones:

```bash
docker compose down                                   # Setup C: with both -f files
cd .. && mv plex-encoding-automation handlebreaks && cd handlebreaks
for v in data db notes; do                            # db only exists in Setup C
  docker volume inspect plex-encoding-automation_$v >/dev/null 2>&1 || continue
  docker volume create handlebreaks_$v
  docker run --rm -v plex-encoding-automation_$v:/from -v handlebreaks_$v:/to alpine cp -a /from/. /to/
done
docker compose up -d --build
```

If this folder is also your native install (Setup C with `HOST_APP_DIR` pointing here), update `HOST_APP_DIR` in `.env` and reinstall the launchd agents with the new path ([Setup A, step 7](Setup-A-Native-macOS#7-start-the-background-services), after `launchctl bootout gui/$(id -u)/local.plex-encoding`). Stop the queue first (**Stop all** on the Status page, right after a file finished) and **Resume** afterwards. Keep the old volumes until everything works, then remove them with `docker volume rm`.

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
