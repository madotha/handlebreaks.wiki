Finished encodes wait in the output folder for your review. When you're happy with one, click **Replace…** next to the original on the **Files** page, or next to the finished entry on the **Status** page (tab **Awaiting review**; replaced files move to **History** as "Replaced").

## Replacing one file

1. **Choose the file name.** It's pre-filled with a suggestion: the original name with its codec tag (`h264`, `x264`, `H.264`, `AVC`, `XviD` …) changed to the encode's codec, e.g. `…WEB.h264-NTB.mkv` → `…WEB.x265-NTB.mkv`. Names without a codec tag get it before the release group (`…WEBRip-LAMA` → `…WEBRip.x265-LAMA`); others keep their name. With `RENAME_GROUP` set, the release group is replaced with yours, and the quality of the preset the file was encoded with follows it (`…x265-donm.rf20.mkv`, or `…x265-donm.avg2000.mkv` for an average bitrate preset; `RENAME_QUALITY=0` turns that off). The tag per codec is set with `RENAME_CODEC_TAGS`. The extension follows the encoded container (e.g. `.mp4` → `.mkv`). Edit the name as you like; with the same name Plex analyzes the item again, with a new name it scans the folder.
2. **Keep or delete the original.** Keeping moves it to `<output folder>/.replaced/` (same folder structure as in the share). The option is on by default; `KEEP_ORIGINALS=0` (Settings → Replace) turns it off by default.
3. **Move and replace:** the encode is moved into the original's folder under the chosen name, and the original is moved away or deleted. The page shows the result. The replace is a job on the server: it finishes even if you reload or leave the page (the file shows **Replacing…** until then), and the web UI checks the folder afterwards on its own, so the list shows the new file either way.

## Replacing several files

Tick files (or whole folders) on the **Files** page and click **Replace selected…**, or tick entries in **Awaiting review** on the **Status** page and click **Replace selected…**, or click **Replace all finished…** there. The list shows every file with a finished encode and its suggested name, which you can edit per file. Plex is then refreshed once per folder.

## Kept originals

Kept originals are listed on the **Status** page under **Kept originals**, where you can delete them permanently (selected ones, or all kept longer than 7 to 365 days). With `KEEP_ORIGINALS_DAYS` they are deleted automatically after that many days (checked hourly while the web UI runs), or on demand with `python3 encoding.py purge-originals [days]`.

## Who moves the files

The move is done by the worker (`encode.sh`), because the web UI may not be allowed to write to the library (in Docker it's mounted read-only): natively with launchd, or in the container if its library mount is writable (see [Setup B, step 5](Setup-B-Docker#5-allow-replacing-optional)). It also runs while an encode is in progress. It never overwrites another file, retries if the NAS briefly refuses the move, and puts the original back if the move fails.

## Plex

With `PLEX_URL` and `PLEX_TOKEN` set (see below), the worker tells Plex right after the move: for the same file name it has Plex **analyze** that movie or episode (a library scan wouldn't notice a same-name replacement, and Plex would keep showing the old codec); for a new name or extension it has Plex **scan just that folder**. The result appears in the replace message.

Without them, do it by hand: **Analyze** the item, or **Scan Library Files** with "Empty trash automatically after every scan" turned off, so the item keeps its watch history. Delete the backups in `.replaced/` once you're happy.

### Connecting Plex

1. Get the token of your Plex server. On the Mac running Plex Media Server: `defaults read com.plexapp.plexmediaserver PlexOnlineToken`. Or in Plex Web: an item → ⋯ → Get Info → View XML, the address ends in `X-Plex-Token=…`. Treat it like a password.
2. Add to `config.env` (gitignored; the token isn't editable or shown in the web UI):
   ```bash
   PLEX_URL="http://127.0.0.1:32400"
   PLEX_TOKEN="…"
   ```
   In the mixed setup ([Setup C](Setup-C-Docker-and-Native-Encoding)), list both addresses, the Mac's and the one seen from the container: `PLEX_URL="http://127.0.0.1:32400 http://host.docker.internal:32400"`. The first that answers is used.
3. **Settings → Plex** shows whether the connection works and which Plex libraries match your shares.

The files must have the same paths for the worker as in your Plex libraries, which is the case when the worker runs on the Plex server's Mac with the same mounts.
