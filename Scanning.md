A scan walks every [share](Shares), reads each video with ffprobe (codec, resolution, duration, bitrate) and sorts it. Start one with **Scan now** on the Files or Status page, per share under **Settings → Shares & scans**, or with `python3 encoding.py scan` (see [Command line](Command-Line)).

## How files are sorted

The first matching rule wins:

1. **Already optimized:** `x265`, `H.265`, `HEVC` or `FuN` in the name, or a video track in H.265 (HEVC), AV1 or H.266 (VVC) according to ffprobe.
2. **Poor release type, filtered out:** LD, MD, TS, Telesync, CAM, HDCAM, TC, Line/Mic Dubbed (as a separate word in the name).
3. **Awaiting review:** an encode with the same name is in the output folder.
4. **Already queued:** waiting in the queue or being encoded.
5. **Skipped** by you (`encoding.py skip`), or part of the legacy baseline from the previous script.
6. Everything else is **offered**, as a numbered list. The numbers stay the same until the next scan; `encoding.py queue` and `skip` refer to them.

New files are marked as new in the list and in the Obsidian note, files whose last encode failed are marked as failed.

## Progress

While a scan of whole shares runs, the Status page's **Scan** panel, the top of the Files page and **Scanning** with a percentage at the top of every page show how far it is. A click on **Scanning** leads to the Scan panel. Scans started on the command line show there too. A scan has two main phases, each with its own percentage:

![The Scan panel on the Status page during a scan](images/scan-progress.png)

1. **Listing files:** walking the shares and reading each file's size and date. The percentage compares against the number of files the last scan of those shares found, so a share's first scan only counts the files found so far. On a rescan of an unchanged library this is most of the time.
2. **Reading files with ffprobe:** only new, changed and previously unreadable files (all files with **Full rescan**). Shows how many of them are read and, after a few seconds, the time left.

At the end it saves the results. The Files page then offers a reload, since it still shows the data from before the scan; the Status page shows the scan's result. On phones a ring around the **Files** icon in the tab bar fills up while a scan runs. Scanning a single file or folder again shows no percentage.

## Speed and resuming

- The first scan reads every file with ffprobe; for a large library this takes a while (roughly 30–60 minutes for 70,000 files over the network). Later scans only read new or changed files (by size and modification time) and files ffprobe couldn't read last time, so a rescan of an unchanged library mostly costs walking the folders (about 2–3 minutes for 70,000 files over NFS).
- `FFPROBE_WORKERS` sets how many files are read at the same time (default: number of CPUs). Lower it if the NAS gets slow during scans.
- A scan saves its ffprobe results as it goes. If it is interrupted (restart, unreachable NAS), the next scan resumes with the remaining files.
- Only one scan runs at a time, whether started in the web UI or in a terminal.

## Single shares, files and folders

- Under **Settings → Shares & scans**, the round arrow of a share is its **Initial scan** as long as it is new, later a **Full rescan** that re-reads all its files with ffprobe (e.g. after files were replaced without their size or date changing). Both only touch that share; the other shares keep their data. On the command line: `scan --share N [--force]`.
- On the **Files** page, the round arrow of a file, of a folder in the list or at the top of the open folder scans just that file or folder again, re-reading it with ffprobe. On phones, tap a file's name to see it.
- **Scan now** scans all shares and only reads new or changed files.

## Automatic rescan

Set `SCAN_INTERVAL` to a number of minutes (in the web UI under **Settings → Shares & scans**, or in `config.env`) to rescan all shares automatically, e.g. `SCAN_INTERVAL=30` for every 30 minutes. `0` turns it off, which is the default.

- The web UI checks once a minute whether the last scan (manual or automatic) is at least that old, and then starts a normal scan of all shares: only new or changed files are read with ffprobe.
- It runs inside the web UI process, so it works whenever the web UI runs: always in Docker, and natively when the web UI's launchd agent is installed. Without the web UI, schedule `python3 encoding.py scan` yourself (e.g. a launchd job with `StartInterval` or a cron job).
- If a scan is already running, the automatic one waits for the next check. Changes to the interval apply within a minute, no restart needed.
- While a share or the output folder isn't reachable, automatic scans wait until it's back.
- The **Status** page shows when the next automatic scan is due. If an automatic scan finds new files, a [notification](Web-UI#notifications) says so.

## Offline shares

All shares must be reachable for a scan: a share whose folder is missing or empty counts as offline, and the scan refuses to run, so a disconnected share never makes files disappear from the list. See [Restarts and offline shares](Restarts-and-Offline-Shares).
