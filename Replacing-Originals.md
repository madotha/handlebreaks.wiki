Finished encodes wait in the output folder for your review. When you're happy with one, click **Replace…** next to the original on the **Files** page, or next to the finished entry on the **Status** page (tab **Awaiting review**; replaced files move to **History** as "Replaced").

## Replacing one file

![The Replace dialog with the suggested name](images/replace-dialog.png)

1. **Choose the file name.** It's pre-filled with a suggestion: the original name with its codec tag (`h264`, `x264`, `H.264`, `AVC`, `XviD` …) changed to the encode's codec, e.g. `…WEB.h264-NTB.mkv` → `…WEB.x265-NTB.mkv`. Names without a codec tag get it before the release group (`…WEBRip-LAMA` → `…WEBRip.x265-LAMA`); others keep their name. With `RENAME_GROUP` set, the release group is replaced with yours, and the quality of the preset the file was encoded with follows it (`…x265-donm.rf20.mkv`, or `…x265-donm.avg2000.mkv` for an average bitrate preset; `RENAME_QUALITY=0` turns that off). The tag per codec is set with `RENAME_CODEC_TAGS`. The extension follows the encoded container (e.g. `.mp4` → `.mkv`). Edit the name as you like; with the same name Plex analyzes the item again, with a new name it scans the folder.
2. **Keep or delete the original.** Keeping moves it to `<output folder>/.replaced/` (same folder structure as in the share). The option is on by default; `KEEP_ORIGINALS=0` (Settings → Replace) turns it off by default.
3. **Move and replace:** the encode is moved into the original's folder under the chosen name, and the original is moved away or deleted. A [progress bar](#progress) shows how it goes. The replace is a job on the server: it finishes even if you reload or leave the page (the file shows **Replacing…** until then), and the web UI checks the folder afterwards on its own, so the list shows the new file either way. Subtitle files named after the original (`Movie.srt`, `Movie.de.forced.srt`, `.ass`, `.sub`/`.idx`, `.vtt` …) get the new name too (since version 4.6), so they still belong to the video; one whose new name is already taken stays as it is, and the result says so.

## Language tag

Optional, off by default: **Settings → Replace → Language tag**. With it on, the suggested name gets a language tag that matches the encode's audio tracks. Release names often say `german.dl` without a German track, or `german.subbed` for German subtitles only, and Sonarr and Radarr judge a re-encoded file's languages by its name alone.

- **The rules:**
  - Main language plus another language → `german.dl`.
  - Main language only → `german`.
  - No audio in the main language → no tag, or the first track's language, e.g. `norwegian`.
  - Subtitles never make a file German. An optional extra tag (e.g. `subbed`) marks files whose only main-language tracks are subtitles.
- **Configurable:** the main language (`ger`; `deu` means the same) and every tag. The words that count as language words have a built-in list (`german`, `dl`, `dubbed`, `subbed`, `engsub`, `geresp`, `multi`, `english` …) that you can replace.
- **What changes:** the original's language words are removed and the tag goes in their place, or before the resolution or source (`1080p`, `WEB`). Only the part after the episode number or year and before the codec tag is touched, so a title like *The German Doctor* stays. Names without an episode number or year only lose language words right before the resolution or source. The tag takes the case of the old words (`GERMAN.DL`).
- **Not counted:** commentary and audio description tracks. If no audio track has a language, the name stays as it is.
- The Replace dialogs show the audio languages under the name, e.g. "Audio: German, English".

### Fixing files already in the library

**Fix language tags…** on the Files page (shown only with the language tag on) checks the ticked files and folders. It reads their audio tracks from the library and lists the files whose name has a different tag, with the corrected name, which you can still edit. **Rename** has the worker rename them, subtitle files included. Plex rescans their folders like after a replace, and **History** shows them as "Renamed".

- Up to 1,000 files are checked per run and up to 500 renamed; run it again for the rest.
- Left out: files in the queue, files being replaced and files with an encode awaiting review, since they're matched by name.
- Sonarr and Radarr see the new name at their next rescan of the series or movie.

## Cancelling a replace

A replace that the worker hasn't started yet can be cancelled: **Cancel** next to the file in the progress bar's **Details**, **Cancel waiting** in the bar for all of them, or **×** next to "Replacing…" in Status → **Awaiting review**. Nothing has been moved at that point, so the original stays in the library and the encode in the output folder, and the file gets its **Replace…** button back. Once the worker has started moving the files (the bar says "moving the files"), the replace can't be cancelled any more and runs to the end (or rolls back if it fails). A kept original is only moved by the worker as part of the replace, so cancelling never touches it either.

## Not happy with an encode?

In Status → **Awaiting review**, the bin icon of an entry, or **Delete selected…** for the ticked entries, deletes the finished encodes from the output folder permanently. The dialog offers:

- **Delete only:** the files are offered again on the Files page.
- **Delete and encode again:** the files are queued again right away, with the **preset** you pick (or the share's preset). The dialog of a single entry shows which preset the encode was made with; the tab's **Preset** column shows it for every entry.

The original in the library is never touched. Files with a replace in progress or already in the queue are left out (cancel the replace first).

## Replacing several files

Tick files (or whole folders) on the **Files** page and click **Replace selected…**, or tick entries in **Awaiting review** on the **Status** page and click **Replace selected…**, or click **Replace all finished…** there. The list shows every file with a finished encode and its suggested name, which you can edit per file. Plex is then refreshed once per folder.

## Progress

While replaces are ongoing, a one-line bar at the top of the **Status** and **Files** pages shows all of them together, also ones started on another page or in another tab: "Replacing 4 of 8", a bar in parts (green = done, light green = moved and being checked in Plex, red = failed, gray = waiting for the worker or moving), the Plex count (✓ updated, … checking, ✗ not updated) and, if some haven't been picked up yet, how many wait for the worker and how many were cancelled. **Details** opens a short list of the files with the state of each (waiting for the worker, moving the files, done, cancelled …); waiting ones can be [cancelled](#cancelling-a-replace) there, all at once with **Cancel waiting**. Replaces started while the bar is shown join it. When all are done it shows a summary for a few seconds and disappears. It stays across reloads, since the server keeps track of the replaces.

![The replace progress bar with its details open](images/replace-progress.png)

## Kept originals

Kept originals are listed on the **Status** page under **Kept originals**, where you can delete them permanently (selected ones, or all kept longer than 7 to 365 days). With `KEEP_ORIGINALS_DAYS` they are deleted automatically after that many days (checked hourly while the web UI runs), or on demand with `python3 encoding.py purge-originals [days]`.

An original whose replacing file is no longer in the library (renamed, moved or deleted), or whose share can't be reached to check, is never deleted automatically or by "older than". To delete it anyway, tick it and **Also when the replacement is missing**. Originals Plex hasn't confirmed yet are also kept by the automatic cleanup.

## Who moves the files

The move is done by the worker (`encode.sh`), because the web UI may not be allowed to write to the library (in Docker it's mounted read-only): natively with launchd, or in the container if its library mount is writable (see [Setup B, step 5](Setup-B-Docker#5-allow-replacing-optional)). It also runs while an encode is in progress. It never overwrites another file, retries if the NAS briefly refuses the move, and puts the original back if the move fails. The library folder is never without the file: under a new name the encode is moved in before the original leaves, under the same name it is swapped in with one rename.

## Plex

With `PLEX_URL` and `PLEX_TOKEN` set (see below), the web UI brings every replace into Plex, much like Sonarr and Radarr do after an upgrade, plus a check they don't do:

1. **One scan per folder.** Plex scans just the file's folder (a partial scan), once no other replace came for that folder for 15 seconds (at most a minute after the first), so a season replaced file by file still gets one scan. A file replaced under the **same name** is also **analyzed**, because a scan alone may not notice it.
2. **Check.** About 10 seconds later the web UI asks Plex for the movie or episode: it must list the new file with the right size, and no longer the old one. If not, Plex scans once more after 90 seconds; if it still doesn't, the replace counts as "Plex not updated".
3. **Result.** Status → History shows **Plex ✓** (updated), **Plex …** (waiting or scanning) or **Plex ✗** next to each replace, and a replace Plex didn't pick up becomes a "Plex not updated" [notification](Web-UI#notifications) with the reason. Kept originals of such a replace are never deleted automatically and are marked under Status → Kept originals.

The movie or episode stays the same item in Plex, so watch history, progress and its "added" date are kept. With "Empty trash automatically after every scan" off in Plex, the old file stays listed as unavailable until you empty the trash, and the check reports "it still lists the old file too".

Without them, do it by hand: **Analyze** the item, or **Scan Library Files** with "Empty trash automatically after every scan" turned off, so the item keeps its watch history. Delete the backups in `.replaced/` once you're happy.

### Connecting Plex

1. Get the token of your Plex server. On the Mac running Plex Media Server: `defaults read com.plexapp.plexmediaserver PlexOnlineToken`. Or in Plex Web: an item → ⋯ → Get Info → View XML, the address ends in `X-Plex-Token=…`. Treat it like a password.
2. Under **Settings → Plex**, enter the server URL and the token and save. The token is write-only: the page shows whether one is set, with **Replace** and **Remove**, but never shows it again. When you change the URL to another server, enter the token again; a stored token is only sent to the servers it was entered for. (Or set `PLEX_URL` and `PLEX_TOKEN` in `config.env`.)
   In the mixed setup ([Setup C](Setup-C-Docker-and-Native-Encoding)), list both addresses, the Mac's and the one seen from the container: `PLEX_URL="http://127.0.0.1:32400 http://host.docker.internal:32400"`. The first that answers is used.
3. **Test connection** shows whether the connection works and which Plex libraries match your shares; it tests what is on the form, before saving, and runs by itself when the page opens with a saved URL and token.

### Plex sees other paths

The check and the scan need the file's path as Plex sees it. When the worker runs on the Plex server's machine with the same mounts, the paths are the same and nothing needs to be set. When Plex runs elsewhere (e.g. on the NAS) and sees the library under other paths, set `PLEX_PATH_MAP` in **Settings → Plex** (or `config.env`): the worker's path, `=`, and Plex's path, several pairs separated by `;`:

```bash
PLEX_PATH_MAP="/Users/me/nfs-shares/PlexMedia=/volume1/PlexMedia"
```

The worker's path is the one in your `SHARE_N` settings (for Setup C: the Mac's path, not the container's). Settings → Plex lists the Plex libraries that match your shares once the mapping is right; replaces in folders no library contains are reported as "Plex not updated: the folder isn't in a Plex library".
