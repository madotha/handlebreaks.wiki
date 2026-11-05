Everything runs on the Mac: the worker encodes with the Mac's HandBrakeCLI (all CPU cores, Apple's AAC encoder), launchd starts it when files are queued, and the web UI runs in a Python virtual environment.

## Requirements

- macOS (uses launchd, `caffeinate`, zsh, and Apple's AAC encoder `ca_aac` from the preset)
- Python 3.9 or later (`python3 --version`; the Xcode Command Line Tools or Homebrew provide it)
- [Homebrew](https://brew.sh) for HandBrakeCLI and ffmpeg (or install them manually)
- The library mounted on the Mac, e.g. as an SMB share from a NAS
- Enough free disk space in the output folder; encoded files stay there until you move them. H.265 files are usually 30–60 % smaller than the H.264 originals, so plan for about half the size of what you encode at a time.

## 1. Install the tools

```bash
brew install handbrake ffmpeg      # HandBrakeCLI and ffprobe
HandBrakeCLI --version
ffprobe -version | head -1
```

The HandBrake *app* alone isn't enough; the command-line version is a separate install. It's also available from [handbrake.fr](https://handbrake.fr/downloads2.php). Without ffmpeg the tool still works, but codec, resolution and bitrate stay empty, and only the file name decides whether a file is already H.265.

## 2. Mount the library

See [Mounting the library](Mounting-the-Library): connect the share in Finder, or with autofs for NFS so it's there right after a restart.

## 3. Get the code

```bash
mkdir -p ~/scripts
git clone https://github.com/madotha/handlebreaks.git ~/scripts/encoding     # or download and unpack the code there
cd ~/scripts/encoding
```

All further commands run in this folder.

## 4. Create the configuration

```bash
cp config.example.env config.env
open -e config.env
```

Set your shares (`SHARE_1`, `SHARE_2`, … with a name each, see [Shares](Shares)) and `ENCODED_DIR`, and `NOTE_DIR` if you want Obsidian notes. Each key is explained in [Configuration](Configuration). Each folder setting already lists a container path after the `:`; it doesn't hurt in a native setup. Presets are set up on first run (see [Presets](Presets)); you can manage them later in the web UI.

## 5. First scan

```bash
python3 encoding.py scan
```

The first scan reads every file with ffprobe, which can take a while over the network (roughly 30–60 minutes for 70,000 files). Later scans only read new or changed files. A scan saves its ffprobe results as it goes, so if it is interrupted, the next scan resumes with the remaining files.

## 6. Install the web UI (optional)

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python3 webui.py           # http://127.0.0.1:7979, stop with Ctrl+C
```

The first visit asks you to create the account with the setup code the command just printed (also in the file `.setup-code` in the install folder), see [Signing in](Web-UI#signing-in). Once the web UI runs as a background service (step 7), the code is in `logs/webui.log`.

## 7. Start the background services

```bash
chmod +x encode.sh status.sh
mkdir -p logs

# Encoding worker: starts as soon as a batch appears in queue/, at login, and after a crash
sed "s|/Users/YOUR_USER/scripts/encoding|$PWD|g" local.plex-encoding.plist \
  > ~/Library/LaunchAgents/local.plex-encoding.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.plex-encoding.plist

# Web UI (only if you did step 6): starts at login and restarts if it stops
sed "s|/Users/YOUR_USER/scripts/encoding|$PWD|g" local.plex-encoding-web.plist \
  > ~/Library/LaunchAgents/local.plex-encoding-web.plist
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.plex-encoding-web.plist
```

The `sed` command fills the plist templates with your install folder.

## 8. Allow access

The first time launchd starts the scripts, macOS may ask whether `zsh`, `HandBrakeCLI` or `python3` may access network volumes or the Downloads folder. Allow it, or grant them access under System Settings → Privacy & Security (Files and Folders, or Full Disk Access). Without it, the worker logs `Library not readable (…): Operation not permitted` and the web UI shows a banner "The worker can't read …". Adding `/bin/zsh` under Full Disk Access is the most reliable fix; macOS may ask again after a system update.

## Next steps

- Open <http://127.0.0.1:7979>, check that every folder under **Settings** has a green ✓, and queue files on the **Files** page. See [Web UI](Web-UI).
- Or use the [command line](Command-Line).
