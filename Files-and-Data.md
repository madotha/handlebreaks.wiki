Everything Handlebreaks creates lives in the data folder: the program folder, `$ENCODING_DATA_DIR` if set, or `/data` in Docker (a Docker volume; in [Setup C](Setup-C-Docker-and-Native-Encoding) the native install folder, with the database in its own volume).

| Path | Content |
|---|---|
| `config.env` | Your settings, see [Configuration](Configuration) |
| `encoding.db` | SQLite database: file inventory with ffprobe data, skipped files, legacy baseline, last numbered list, encode results, entries dismissed on the Status page, notifications of the last 7 days. It must be on a local disk. |
| `presets/` | The presets, one HandBrake export file each, see [Presets](Presets) |
| `queue/`, `processing/`, `done/` | Batch files: waiting, being encoded, finished |
| `logs/encode.log` | Worker log |
| `logs/results.tsv` | One line per encoded file (OK, FAIL, MISSING, EXISTS, STOPPED); copied into the database |
| `logs/fail-*.log` | HandBrake log of a failed encode |
| `logs/encodes.tsv` | Preset and quality of every finished encode (for the suggested file name) |
| `logs/current.txt`, `logs/progress.log`, `logs/run.txt` | The file being encoded, HandBrake's progress output, and the batches of the run in progress |
| `logs/worker-wait.txt` | Why the worker is waiting instead of encoding (share offline or not readable, HandBrakeCLI missing, or a file operation that hangs), for the web UI's banner; deleted once it gets going |
| `logs/launchd.log`, `logs/webui.log` | Output of the launchd agents (Setup A) |
| `handbrake-worker.json` | What the encoding worker's HandBrakeCLI supports, for the preset editor |
| `replace/`, `replace-running/`, `replace-done/` | Replace jobs from the web UI, the jobs the worker is carrying out, and their results (`replace/` stays empty when there's nothing to do; the worker moves a job into `replace-running/` before it touches a file, so until then it can be cancelled; up to version 3.8 the results were in `replace/done/`) |
| `cancelled.txt` | Entries removed from the run in progress (skipped by the worker, deleted when the run ends) |
| `pause-encode.txt`, `logs/encode-pause.txt` | A request to pause the running encode (deleted to continue it), and the worker's record of the encode's pauses |
| `stop.txt`, `paused` | A stop request for the running encode, and the pause after **Stop all**, listing the files it holds back (deleted by **Resume**, or by itself once none of them is waiting) |
| `.handbrake-cache.json` | HandBrakeCLI's encoders and built-in presets, read again when HandBrakeCLI changes |
| `.secret_key` | Key for the web UI's session cookies, created once. Deleting it signs out every browser |
| `auth.json` | The web UI's account: user name and password hash, the two-factor secret and recovery code hashes, the session generation and which single sign-on provider has worked (readable only by its owner). Include it in backups; without it the web UI asks for a new account |
| `api-tokens.json` | The [API](API) tokens: name, scopes, expiry, allowed addresses, last use, and only a SHA-256 hash of each token (readable only by its owner). Include it in backups, or create new tokens after a restore |
| `.setup-code` | The one-time code for creating the account; only exists until the account does |

In the output folder:

| Path | Content |
|---|---|
| `<output folder>/` | Finished encodes awaiting review |
| `<output folder>/.inprogress/` | The encode in progress; moved up only when it succeeded |
| `<output folder>/.replaced/` | Originals kept by **Replace…**, with the same folder structure as in the share |

## How the parts work together

The parts only talk to each other through files in the data folder, so the web UI, the command line and the worker can run in different processes, or (in Setup C) on the Mac and in a container:

- **Queueing** (web UI or `encoding.py queue`) writes a batch file into `queue/`. Files are identified as `share<N>/<path in the share>`, which is why share numbers must never change.
- **The worker** (`encode.sh`) is started by launchd as soon as `queue/` has a batch or `replace/` a job, at login and while a batch is left in `processing/` (natively), or checks every 30 seconds (Docker). It moves batches through `processing/` to `done/`, encodes one file at a time and logs each result in `logs/results.tsv`, which the web UI and the command line import into the database.
- **Replacing** is a job file in `replace/`, carried out by the worker, because only the worker may write to the library.
- **Stopping and removing** entries from a running run are requests in `stop.txt` and `cancelled.txt` that the worker checks while it encodes.

## Backup and restore

Handlebreaks keeps its database in **SQLite** (`encoding.db`); there is no other database backend yet. A PostgreSQL option is planned; this section will cover it once it exists.

The database holds the file inventory, encode results, skipped files, the legacy baseline, dismissed entries and notifications. It holds **no settings**: those are in `config.env` (and `.env` for Docker), the presets in `presets/`. A lost database can be rebuilt by a scan, but the results history and your skipped files would be gone.

### Where the database is

| Setup | Location |
|---|---|
| [A: native](Setup-A-Native-macOS) | `encoding.db` in the program folder |
| [B: Docker](Setup-B-Docker) | `/data/encoding.db` in the Docker volume `<project>_data` (usually `handlebreaks_data`) |
| [C: Docker + native encoding](Setup-C-Docker-and-Native-Encoding) | `/db/encoding.db` in the Docker volume `<project>_db` (usually `handlebreaks_db`) |

The project is the name of the folder you cloned into, or what you passed to `docker compose -p`; `docker volume ls` lists the volumes. Docker volumes live inside Docker's VM on macOS, so they don't show up in Finder.

### Back up

Use SQLite's own backup, not a plain file copy: it is safe while the web UI is running, while a copy can miss recent changes that SQLite still keeps in `encoding.db-wal`. The commands write `encoding.db-backup-<date>` into the current folder (git ignores this name in the program folder).

Setup A (in the program folder):

```bash
python3 -c "import sqlite3; s=sqlite3.connect('encoding.db'); d=sqlite3.connect('encoding.db-backup-$(date +%F)'); s.backup(d); d.close()"
```

Setups B and C (in the folder you cloned into; the container must be running; Setup B: use `/data/encoding.db` instead of `/db/encoding.db`):

```bash
docker exec handlebreaks python3 -c "import sqlite3; s=sqlite3.connect('/db/encoding.db'); d=sqlite3.connect('/tmp/backup.db'); s.backup(d); d.close()"
docker cp handlebreaks:/tmp/backup.db "encoding.db-backup-$(date +%F)"
docker exec handlebreaks rm /tmp/backup.db
```

The backup is a normal SQLite file: open it with DB Browser for SQLite, `sqlite3` or Python to read it. For a complete backup, also keep `config.env`, `.env` (Docker), `presets/` and `logs/results.tsv`.

### Restore (or move to another machine)

This replaces the current database. On a new machine, install the same setup first (with your `config.env` and presets), then restore. Use the same or a newer Handlebreaks version as the backup; a newer version migrates the database on its first start.

Setup A: stop the web UI and make sure nothing is encoding, then copy the backup in place:

```bash
launchctl bootout gui/$(id -u)/local.plex-encoding-web
rm -f encoding.db encoding.db-wal encoding.db-shm
cp encoding.db-backup-2026-10-29 encoding.db
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.plex-encoding-web.plist
```

Setups B and C: stop the container and copy the backup into the volume (Setup C: `handlebreaks_db` and `/db`; Setup B: `handlebreaks_data`, mounted as `/db` here too):

```bash
docker compose down
docker run --rm -v handlebreaks_db:/db -v "$PWD":/backup alpine sh -c \
  'rm -f /db/encoding.db /db/encoding.db-wal /db/encoding.db-shm &&
   cp /backup/encoding.db-backup-2026-10-29 /db/encoding.db && chown 1000:1000 /db /db/encoding.db'
docker compose up -d
```

`docker compose` needs the same compose files as usual (Setup C: both `-f` files, unless `COMPOSE_FILE` in `.env` sets them). The container runs as user 1000, hence the `chown` (SQLite also needs to write next to the database file, even to read it).
