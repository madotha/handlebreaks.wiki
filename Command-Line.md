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
zsh status.sh                               # live view (one bar per pass for 2-pass encodes), Ctrl+C ends only the view
```

The numbers always refer to the list from the latest scan; they stay the same until the next scan. Skips are stored by full path, so a renamed file appears again.

**Docker:** prefix each command with `docker compose exec encoding`, e.g. `docker compose exec encoding python3 encoding.py status`. In [Setup C](Setup-C-Docker-and-Native-Encoding), run `encoding.py` only inside the container, with both compose files.

**Careful:** `scan` and `queue` have real effects. A queued batch is picked up by the worker right away and starts encoding.

## Web UI account

```bash
python3 webui.py --set-password             # new password for the account (asks twice); signs out every device
python3 webui.py --set-password --user NAME # also rename it, or create the account without the setup code
python3 webui.py --disable-mfa              # turn off two-factor authentication (lost phone and recovery codes)
python3 webui.py --check-settings           # config.example.env keys without a settings field
```

`--set-password` also turns the password login back on if it was turned off. Without a terminal it reads the password from the first line of its input, e.g. `docker compose exec -T encoding python3 webui.py --set-password < pw.txt`. Natively run it with the web UI's Python (`.venv/bin/python3 webui.py …`); in Docker prefix it with `docker compose exec encoding` (Setup C: with both compose files).

## API tokens

```bash
python3 webui.py --create-token NAME --scopes dashboard          # prints the token once (stdout); scopes: a set (dashboard, read, automation) or names separated by commas
python3 webui.py --create-token NAME --scopes replace:write,review:read --opt-in   # --opt-in confirms scopes that change the library
python3 webui.py --create-token NAME --scopes status:read,queue:read --expires 30 --allow 192.168.1.20
python3 webui.py --list-tokens                                   # id, state, name, scopes, expiry, last use
python3 webui.py --revoke-token ID                               # or --revoke-token all
python3 webui.py --check-api                                     # API routes without scope or docs (the image workflow runs it)
```

`--expires` takes 30, 90 (default), 365 or `never`. In Docker, prefix the commands with `docker compose exec encoding`. See [API](API).

