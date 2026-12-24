| Problem | Check |
|---|---|
| `config.env is missing` | Create it: `cp config.example.env config.env` |
| `Movies, Shows not reachable. Is the NAS mounted?` (share names) | Is the share mounted? Do the paths in `config.env` (or `.env` for Docker) match? |
| Banner "Not reachable" in the web UI, or the worker logs `Library or output folder went offline` or `Share not reachable (…), back in the queue` | Mount the share again; the worker continues on its own. In Docker, restart the container if the banner stays, see [Restarts and offline shares](Restarts-and-Offline-Shares) |
| Banner "The worker can't read …" or the worker logs `Library not readable (…): Operation not permitted` | macOS blocks launchd jobs from the network volume: add `/bin/zsh` under System Settings → Privacy & Security → Full Disk Access (or allow network volumes for zsh under Files & Folders), see [Setup A, step 8](Setup-A-Native-macOS#8-allow-access). macOS can ask again after updates. The worker retries every 5 minutes |
| Banner "Encoding waits: Moving the file has been waiting since …", or the worker stops after an encode reaches 100 % and doesn't continue, e.g. after `brew upgrade` (macOS) | Homebrew installed a new Python (or HandBrakeCLI), and macOS asks again whether it may access the network volume. Until that is answered, the worker waits inside its file move. Look for the macOS dialog and allow it, or allow network volumes for Python under System Settings → Privacy & Security → Files & Folders. The worker then continues on its own. Since 4.5.3 the web UI shows a banner while a file operation of the worker takes longer than a minute, and `logs/encode.log` says `… hangs since …` |
| Banner "The worker can't read …" with `Permission denied` | The user the worker runs as may not read the share; check the folder's permissions (in Docker: the mount's owner and UID) |
| Banner "The worker can't reach …", or the worker logs `Library not reachable` although the share is mounted | The share isn't mounted (or is empty) on the machine that encodes, e.g. the Mac in [Setup C](Setup-C-Docker-and-Native-Encoding) while Docker sees it fine; on macOS also check the privacy permissions above |
| `HandBrakeCLI not found` | Install HandBrakeCLI (not just the app) to `/opt/homebrew/bin` or `/usr/local/bin` |
| Codec and bitrate stay empty | Install ffmpeg (`brew install ffmpeg`), then scan again |
| The web UI asks for a setup code | No account exists yet (new install, update to 4.0, or `auth.json` was deleted): the code is in the web UI's log (`docker compose logs encoding \| grep "setup code"`, natively `logs/webui.log`) and in `.setup-code` in the data folder. See [Signing in](Web-UI#signing-in) |
| Forgot the password, or "Too many failed attempts" | Set a new one with `python3 webui.py --set-password` (Docker: `docker compose exec encoding python3 webui.py --set-password`). The wait after failed attempts ends by itself after at most 15 minutes, or when the web UI restarts |
| Single sign-on: "may not use Handlebreaks" | The user isn't in **Allowed users** or **Allowed groups** (Settings → Login & security). For groups, the provider must send the `groups` claim: add the scope `groups` (Pocket ID, Authelia) and check the user's groups at the provider |
| Single sign-on: the provider shows "invalid redirect URI" | Register exactly the redirect URL shown under Settings → Login & security at the provider; behind a reverse proxy, set **Redirect URL** to the address the browser sees |
| Single sign-on: "certificate isn't trusted" or "can't be reached" | The machine running the web UI (in Docker: the container) must reach the issuer URL and trust its certificate; self-signed certificates aren't supported |
| Single sign-on: "ID token has expired" or "issued in the future" | The clocks of the provider and the web UI's machine differ by more than 2 minutes |
| Two-factor: the code is always wrong | The clocks of the phone and the machine running Handlebreaks must agree within about 30 seconds (turn on automatic time on both). No phone and no recovery code: `python3 webui.py --disable-mfa` on the machine (Docker: `docker compose exec encoding python3 webui.py --disable-mfa`) |
| Signed out on every device at once | Someone changed the password or used **Sign out everywhere else**, or `.secret_key` was deleted |
| An encode failed | `logs/fail-<date>.log` contains HandBrake's log |
| Docker: folders show ✗ in the settings | Paths in `.env` and Docker Desktop file sharing |
| `A scan is already running.` | Wait for the other scan (web UI or terminal) to finish |
| A preset setting is marked "ignored by the worker" | The encoding HandBrakeCLI is older than the HandBrake that made the preset, see [Presets](Presets#compatibility-with-handbrakecli) |
| **Replace…** refuses a file | The reason is next to it, and what to do about it under [Checks before replacing](Replacing-Originals#checks-before-replacing) |
| "The worker hasn't picked up the files yet" after **Replace…**, or replaces stay at "waiting" | The worker moves the files: check that it runs (banners in the web UI, `logs/encode.log`), and in Docker that the library is mounted writable, see [Setup B, step 5](Setup-B-Docker#5-allow-replacing-optional) |
| Status shows **no connection**, or a page says the server can't be reached | The web UI doesn't answer: is the machine awake and Docker or the web UI running? The page goes on by itself once it answers. Nothing you ticked on it is lost |
| Plex still shows the old codec after a replace, or "Plex not updated" | Check **Settings → Plex** (connection, matching libraries). "isn't in a Plex library": set `PLEX_PATH_MAP`, see [Plex sees other paths](Replacing-Originals#plex-sees-other-paths). "still lists the old file too": empty the trash in Plex, or turn on "Empty trash automatically after every scan". Otherwise analyze the item in Plex by hand, see [Replacing originals](Replacing-Originals#plex) |

Logs: `logs/encode.log` (worker), `logs/launchd.log` and `logs/webui.log` (native launchd agents), `docker compose logs -f` (Docker). See [Files and data](Files-and-Data).

## Locked out of the web UI

Every way back in works on the machine running Handlebreaks, never through the web UI itself, so nobody else can use them. Run the commands with the web UI's Python in the install folder (Setup A) or inside the container. Pick the prefix for your setup:

| Setup | Prefix |
|---|---|
| A (native) | in the install folder: `.venv/bin/python3 webui.py …` |
| B (Docker) | in the folder with `docker-compose.yml`: `docker compose exec encoding python3 webui.py …` |
| C (Docker + native encoding) | in the native install folder: `docker compose -f docker-compose.yml -f docker-compose.hybrid.yml exec encoding python3 webui.py …` |

The changes take effect right away; the web UI doesn't need a restart.

| Situation | Way back in |
|---|---|
| Forgot the password | `… --set-password` sets a new one (it asks twice) and signs out every device. Add `--user NAME` to change the user name too. |
| "Too many failed attempts" | Wait: the pause ends by itself after at most 15 minutes. Restarting the web UI (`docker compose restart`, or `launchctl kickstart -k gui/$(id -u)/local.plex-encoding-web`) ends it at once. |
| Lost the phone with the authenticator app | Sign in with one of the [recovery codes](Web-UI#two-factor-authentication) instead of the code, then set up two-factor again. Without recovery codes: `… --disable-mfa` turns two-factor off; the password alone works again. |
| Single sign-on doesn't work (provider down, client deleted, wrong settings) and the password login is turned off | `… --set-password` turns the password login back on in `config.env` and sets a new password. If the environment variable `AUTH_PASSWORD_LOGIN=0` is set (e.g. in `docker-compose.override.yml`), remove it or set it to `1` and run `docker compose up -d`; the command warns about this. Turning single sign-on off (`AUTH_OIDC_ENABLED=0`) also brings the password login back by itself. |
| Single sign-on says "may not use Handlebreaks" | Your user or group isn't allowed. Sign in with the password and add it under Settings → Login & security, or set `AUTH_OIDC_ALLOWED_USERS` / `AUTH_OIDC_ALLOWED_GROUPS` as environment variable. |
| Only single sign-on was ever used, no password account | `… --set-password --user NAME` creates a password account. |
| The page asks for a setup code | There is no account (new install, or `auth.json` was deleted): the code is in the log (`docker compose logs encoding \| grep "setup code"`, natively `logs/webui.log`) and in `.setup-code` in the data folder. Or create the account with `… --set-password --user NAME`. |

Restoring `auth.json` from a backup (see [Files and data](Files-and-Data)) also brings back the account as it was, with its password and two-factor setting.

