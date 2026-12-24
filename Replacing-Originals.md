Finished encodes wait in the output folder for your review. When you're happy with one, click **Replace…** next to the original on the **Files** page, or next to the finished entry on the **Status** page (tab **Awaiting review**; replaced files move to **History** as "Replaced").

## Replacing one file

**Replace…** opens a panel at the right (on phones a sheet from the bottom). It shows what replacing saves, and both files with codec, resolution, bitrate and size. The arrows at its top go to the next and the previous file of the list.

![The Replace panel with the suggested name](images/replace-panel.png)

1. **Choose the file name.** It's pre-filled with a suggestion: the original name with its codec tag (`h264`, `x264`, `H.264`, `AVC`, `XviD` …) changed to the encode's codec, e.g. `…WEB.h264-NTB.mkv` → `…WEB.x265-NTB.mkv`. Names without a codec tag get it before the release group (`…WEBRip-LAMA` → `…WEBRip.x265-LAMA`); others keep their name. With `RENAME_GROUP` set, the release group is replaced with yours, and the quality of the preset the file was encoded with follows it (`…x265-donm.rf20.mkv`, or `…x265-donm.avg2000.mkv` for an average bitrate preset; `RENAME_QUALITY=0` turns that off). The tag per codec is set with `RENAME_CODEC_TAGS`. The extension follows the encoded container (e.g. `.mp4` → `.mkv`). Edit the name as you like; with the same name Plex analyzes the item again, with a new name it scans the folder.
2. **Keep or delete the original.** Keeping moves it to `<output folder>/.replaced/` (same folder structure as in the share). It is recommended and ticked by default; `KEEP_ORIGINALS=0` (Settings → Replace) changes the default.
3. **Move and replace:** the encode is moved into the original's folder under the chosen name, and the original is moved away or deleted. The panel shows how it goes; when you close it, a [progress bar](#progress) at the top of the page does. The replace is a job on the server: it finishes even if you reload or leave the page (the file shows **Replacing…** until then), and the web UI checks the folder afterwards on its own, so the list shows the new file either way. Subtitle files named after the original (`Movie.srt`, `Movie.de.forced.srt`, `.ass`, `.sub`/`.idx`, `.vtt` …) get the new name too (since version 4.6), so they still belong to the video; one whose new name is already taken stays as it is, and the result says so.

## Replacing several files

Tick files or whole folders on the **Files** page, or entries in Status → **Awaiting review**, and click **Replace selected…**. **Replace all finished…** in Awaiting review takes every finished encode of the library. Ticked files without a finished encode are left out; **Show the N** in the panel names them. Up to 500 files can be replaced at a time.

![The Replace panel with many files, by folder](images/replace-many.png)

- The panel opens at once, also for hundreds of files. The suggested names appear as the encodes are read, and you can edit names meanwhile. **Replace the N ready** starts with the files whose name is there; the others stay in Awaiting review.
- Click a name to edit it. Untick a file or a folder to leave it out.
- From 12 files on, the panel takes the whole width (**Narrow panel** makes it smaller) and has tabs: **Need a change**, **Edited** and **Left out**. **Jump to the next problem** leads through the files that need a change. From 100 files on, the list is by folder; files in folders you don't open get the suggested name.
- After **Replace N originals** the panel shows how many are done, moving, waiting and failed. **Cancel the N waiting** stops what hasn't started, and **Open the N failed** opens those again. You can close the panel at any time.

Plex is refreshed once per folder.

## Checks before replacing

All files are checked again when you start. If one of them can't be replaced, none is, and the panel shows the reason next to the file:

| Reason | What to do |
|---|---|
| A file with this name already exists in the folder | Choose another name. A replace never overwrites another file. |
| Same name as another file in this list | Change one of the names. |
| The original isn't in the library any more, or has changed since the last scan | [Scan the file or folder again](Scanning#single-shares-files-and-folders), then retry. |
| The share can't be reached right now | Wait until it is back, see [Restarts and offline shares](Restarts-and-Offline-Shares). |
| The encode isn't the one shown here any more | It was encoded again or deleted meanwhile. Click **Read the list again**. |
| This encode was made from another file with the same name | It belongs to the file named there. Replace that one. |
| Another file in this list has the same name, so it is unclear whose encode this is | Leave one of the two out. |
| ffprobe couldn't read this encode, it may be damaged | Play it to check it, or [delete it and encode again](#not-happy-with-an-encode). It can only replace an original that is kept. |

What a new name can't solve is left out with one click: **Leave out the N that can't be replaced** below the list.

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
- The Replace panel shows the audio languages with the name.

### Fixing files already in the library

**Fix language tags…** on the Files page (shown only with the language tag on) checks the ticked files and folders. It reads their audio tracks from the library and lists the files whose name has a different tag as they are found, with the corrected name, which you can still edit. Untick a file to leave it out. **Rename N files** has the worker rename them, subtitle files included. Plex rescans their folders like after a replace, and **History** shows them as "Renamed".

- 1,000 files are read at a time; **Read the next N** goes on with the rest. At most 500 are renamed at a time.
- Left out: files in the queue, files being replaced and files with an encode awaiting review, since they're matched by name. The panel says how many files aren't listed and why, for example because their name needs no change.
- Sonarr and Radarr see the new name at their next rescan of the series or movie.

## Cancelling a replace

A replace that the worker hasn't started yet can be cancelled: **Cancel** next to the file in the progress bar's **Details**, **Cancel waiting** in the bar for all of them, **Cancel the N waiting** in the panel, or **×** next to "Replacing…" in Status → **Awaiting review** and on the Files page. Nothing has been moved at that point, so the original stays in the library and the encode in the output folder, and the file gets its **Replace…** button back. Once the worker has started moving the files (the bar says "moving"), the replace can't be cancelled any more and runs to the end (or rolls back if it fails). A kept original is only moved by the worker as part of the replace, so cancelling never touches it either.

## Not happy with an encode?

The bin next to a finished encode (Status → **Awaiting review** and the **Files** page), or **Delete selected…** for the ticked entries in Awaiting review, deletes encodes from the output folder permanently. A panel lists them with their size and preset; untick what you want to keep. Then choose:

- **Delete only:** the files are offered again on the Files page.
- **Delete and encode again:** the files go to the end of the queue, with the **preset** you pick (or the share's preset).

The original in the library is never touched. Files that are being replaced or already in the queue can't be chosen, and the panel says why (cancel the replace first). An encode that was made again after the list was shown isn't deleted either.

## Progress

While replaces are ongoing, a bar at the top of the **Status** and **Files** pages shows all of them together, also ones started on another page or in another tab: how many are done, moving, waiting and failed, and with Plex how many are confirmed, being checked or not found. **Details** lists the files with their state; waiting ones can be [cancelled](#cancelling-a-replace) there, all at once with **Cancel waiting**, and failed ones show the reason. Replaces started meanwhile join it. When all are done it shows a summary for a few seconds and disappears. It stays across reloads, since the server keeps track of the replaces. Renames by **Fix language tags…** show there, too.

![The progress bar with its details open](images/replace-progress.png)

## Kept originals

Kept originals are listed on the **Status** page under **Kept originals**, where you can delete them permanently (ticked ones, or all kept longer than 7 to 365 days). With `KEEP_ORIGINALS_DAYS` they are deleted automatically after that many days (checked hourly while the web UI runs), or on demand with `python3 encoding.py purge-originals [days]`.

An original whose replacing file is no longer in the library (renamed, moved or deleted), or whose share can't be reached to check, is never deleted automatically or by "older than". To delete it anyway, tick it and **Also when the replacement is missing**. Originals Plex hasn't confirmed yet are also kept by the automatic cleanup.

## Who moves the files

The move is done by the worker (`encode.sh`), because the web UI may not be allowed to write to the library (in Docker it's mounted read-only): natively with launchd, or in the container if its library mount is writable (see [Setup B, step 5](Setup-B-Docker#5-allow-replacing-optional)). It also runs while an encode is in progress. It never overwrites another file, retries if the NAS briefly refuses the move, and puts the original back if the move fails. The library folder is never without the file: under a new name the encode is moved in before the original leaves, under the same name it is swapped in with one rename.

## Plex

With `PLEX_URL` and `PLEX_TOKEN` set (see below), the web UI brings every replace into Plex, much like Sonarr and Radarr do after an upgrade, plus a check they don't do:

1. **One scan per folder.** Plex scans just the file's folder (a partial scan), once no other replace came for that folder for 15 seconds (at most a minute after the first), so a season replaced file by file still gets one scan. A file replaced under the **same name** is also **analyzed**, because a scan alone may not notice it.
2. **Check.** About 10 seconds later the web UI asks Plex for the movie or episode: it must list the new file with the right size, and no longer the old one. If not, Plex scans once more after 90 seconds; if it still doesn't, the replace counts as "Plex not updated".
3. **Result.** Status → History shows **Plex updated**, **Plex checking** (waiting or scanning) or **Plex not updated** next to each replace, and a replace Plex didn't pick up becomes a "Plex not updated" [notification](Web-UI#notifications) with the reason. Kept originals of such a replace are never deleted automatically and are marked under Status → Kept originals.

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
