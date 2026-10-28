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
| `logs/worker-wait.txt` | Why the worker is waiting instead of encoding (share offline or not readable, HandBrakeCLI missing), for the web UI's banner; deleted once it gets going |
| `logs/launchd.log`, `logs/webui.log` | Output of the launchd agents (Setup A) |
| `handbrake-worker.json` | What the encoding worker's HandBrakeCLI supports, for the preset editor |
| `replace/`, `replace-done/` | Replace jobs from the web UI and their results (`replace/` stays empty when there's nothing to do; up to version 3.8 the results were in `replace/done/`) |
| `cancelled.txt` | Entries removed from the run in progress (skipped by the worker, deleted when the run ends) |
| `stop.txt`, `paused` | A stop request for the running encode, and the pause after **Stop all** (deleted by **Resume**) |
| `.handbrake-cache.json` | HandBrakeCLI's encoders and built-in presets, read again when HandBrakeCLI changes |
| `.secret_key` | Key for the web UI's session cookies, created once |

In the output folder:

| Path | Content |
|---|---|
| `<output folder>/` | Finished encodes awaiting review |
| `<output folder>/.inprogress/` | The encode in progress; moved up only when it succeeded |
| `<output folder>/.replaced/` | Originals kept by **Replace…**, with the same folder structure as in the share |

## How the parts work together

The parts only talk to each other through files in the data folder, so the web UI, the command line and the worker can run in different processes, or (in Setup C) on the Mac and in a container:

- **Queueing** (web UI or `encoding.py queue`) writes a batch file into `queue/`. Files are identified as `share<N>/<path in the share>`, which is why share numbers must never change.
- **The worker** (`encode.sh`) is started by launchd as soon as `queue/` has a batch (natively), or checks every 30 seconds (Docker). It moves batches through `processing/` to `done/`, encodes one file at a time and logs each result in `logs/results.tsv`, which the web UI and the command line import into the database.
- **Replacing** is a job file in `replace/`, carried out by the worker, because only the worker may write to the library.
- **Stopping and removing** entries from a running run are requests in `stop.txt` and `cancelled.txt` that the worker checks while it encodes.
