Everything the web UI does for scanning and queueing also works on the command line.

```bash
python3 encoding.py scan                    # find candidates, numbered list
python3 encoding.py scan --no-probe         # faster, without ffprobe
python3 encoding.py scan --json             # the result as JSON
python3 encoding.py scan --share 3          # only share 3, e.g. after adding it
python3 encoding.py scan --share 3 --force  # share 3 again from scratch: re-read every file with ffprobe
python3 encoding.py queue all               # queue everything in the list
python3 encoding.py queue 1,2,5-8           # queue by number
python3 encoding.py queue 1,2 --preset <id> # queue with another preset (see Presets)
python3 encoding.py queue all -3 -7 --skip-rest
                                            # everything except 3 and 7, and hide those two
python3 encoding.py skip 4                  # hide a file permanently (until its name changes)
python3 encoding.py skipped                 # list hidden files
python3 encoding.py unskip 2                # show number 2 of that list again
python3 encoding.py status                  # current progress
python3 encoding.py purge-originals [days]  # delete kept originals older than N days (default KEEP_ORIGINALS_DAYS)
python3 encoding.py preset-check            # what the encoding HandBrakeCLI supports of each preset
python3 encoding.py version
zsh status.sh                               # live view, Ctrl+C ends only the view
```

The numbers always refer to the list from the latest scan; they stay the same until the next scan. Skips are stored by full path, so a renamed file appears again.

**Docker:** prefix each command with `docker compose exec encoding`, e.g. `docker compose exec encoding python3 encoding.py status`. In [Setup C](Setup-C-Docker-and-Native-Encoding), run `encoding.py` only inside the container, with both compose files.

**Careful:** `scan` and `queue` have real effects. A queued batch is picked up by the worker right away and starts encoding.
