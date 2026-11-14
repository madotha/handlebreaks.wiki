The library consists of shares: folders that are scanned (read only), each with a name and a preset. There's no fixed split into movies and TV shows; use as many shares as your library has folders. Manage them in the web UI (**Settings → Shares & scans**) or in `config.env`:

```bash
SHARE_1="/Volumes/Media/Movies:/media/Movies"
SHARE_1_NAME="Movies"
SHARE_1_PRESET=""                                 # empty = DEFAULT_PRESET
SHARE_2="/Volumes/Media/Anime:/media/Anime"
SHARE_2_NAME="Anime"
SHARE_2_PRESET="anime-x265-10bit"                 # a preset id, see Presets
```

- Each share appears as its own top-level folder in the web UI and in the stats.
- The `:` separates fallback paths of the *same* folder (Mac path, container path), not different folders.
- **Keep each share's number.** It is part of how files are stored in the database (skipped files, results, the queue), so renaming a share is fine but renumbering isn't. To remove a share, use its delete button in the web UI or comment its lines out; a commented-out number is never reused. Its files disappear from the list with the next scan.
- **Scanning a single share:** see [Scanning](Scanning#single-shares-files-and-folders). The Files page lists shares that haven't been scanned yet.
- All shares must be reachable for a full scan, so a disconnected share never makes files disappear from the list. The worker only needs the shares it has files of; an unreachable one holds back only its own files. See [Restarts and offline shares](Restarts-and-Offline-Shares).
- Finished files from all shares land in the same output folder. Two files with the same name from different shares can't both be there: the second one is logged as `EXISTS`.
- **Docker:** shares inside `HOST_MEDIA_DIR` are `/media/<folder>` in the container; a share on another volume needs its own mount, see [Setup B, step 1](Setup-B-Docker#1-get-the-two-files-and-configure-the-paths).
