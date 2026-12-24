## `config.env`

All machine-specific settings live in `config.env` in the data folder (the program folder, or `/data` in Docker). It is created from `config.example.env`, which documents every key, and stays out of git. Edit it with a text editor or in the web UI under **Settings** (changes apply immediately).

Write values in double quotes and use `"$HOME"` rather than `~`. A folder setting can list several paths separated by `:`, and the first one that exists is used. That way one `config.env` works on the Mac and in the container (e.g. `"/Volumes/Media/Movies:/media/Movies"`).

### Library and encoding

| Key | Meaning |
|---|---|
| `SHARE_1`, `SHARE_2`, … | The shares (library folders) to scan, read only. See [Shares](Shares). |
| `SHARE_N_NAME` | Name of share N, shown everywhere. Defaults to the folder name. |
| `SHARE_N_PRESET` | Preset id for share N. Empty = `DEFAULT_PRESET`. |
| `DEFAULT_PRESET` | Preset id used for shares without their own. See [Presets](Presets). |
| `ENCODED_DIR` | Output folder for finished files, created if missing |
| `WORKER_ENABLED` | Docker only: `1` encodes in the container, `0` only runs web UI and scans. The environment variable of the same name overrides it. |

### Scans

| Key | Meaning |
|---|---|
| `SCAN_INTERVAL` | Automatic rescan of all shares, in **minutes**: a scan starts once the last scan is that old. `0` (default) = off. See [Automatic rescan](Scanning#automatic-rescan). |
| `FFPROBE_WORKERS` | How many files ffprobe reads at the same time during scans. Empty (default) = number of CPUs. Lower it if the NAS struggles during scans. |

### Obsidian

| Key | Meaning |
|---|---|
| `NOTE_DIR` | Obsidian folder for "Encoding To-Do.md" and "Encoding Status.md". Leave empty to skip notes. |
| `STATUS_NOTE_ENABLED` | `1` updates the status note every minute while encoding; `0` turns it off |

### Web UI

| Key | Meaning |
|---|---|
| `DATE_FORMAT` | How the web UI shows dates, always followed by the time (24 h): `YYYY-MM-DD` (default), `DD-MM-YYYY`, `MM-DD-YYYY`, `DD.MM.YYYY`, `DD/MM/YYYY` or `MM/DD/YYYY`. Settings → Appearance. The date pickers of the Files filter follow the browser's language instead. |
| `FILES_DEFAULT_FILTERS` | Filters the Files page starts with, as a query string: `codec` (`group:good`, `group:other`, `unknown` or a codec name such as `h264`), `status` (`offer`, `queued`, `waiting`, `h265`, `bad`, `skipped`, `baseline`; may repeat) and `added` (a range from `ADDED_FILTERS`), e.g. `codec=group%3Aother&added=24h` for "Not optimized" and the last 24 hours. Empty = all files. Settings → Pages. |
| `ADDED_FILTERS` | The "Added" choices of the Files page: `label=range` pairs separated by `;`. A range is `<newer>-<older>`, each a number with `h`, `d`, `w`, `m` (months) or `y` (years), either side optional: `24h` = last 24 hours, `3m-1m` = 1 to 3 months ago, `-1y` = older than a year. Missing = last 24 hours, 7 days and 30 days; empty = none (the custom date range is always offered). Settings → Pages. |
| `UI_STYLE` | Theme: `modern` (default), `retro` (inspired by Windows ME) or `millennium` (inspired by Windows XP). Retro and Millennium are light only and ignore `UI_THEME` and `UI_ACCENT`. **Use the chosen theme in this browser only** on the Appearance page overrides it for one browser. |
| `UI_THEME` | Mode of the Modern theme: `auto` (default, **System**), `light` or `dark`. The theme button in the sidebar (on phones below the list of settings pages) overrides it for one browser. Settings → Appearance, like the other `UI_` keys. |
| `UI_ACCENT` | Color of buttons, links and selections: `amber` (default), `blue`, `teal`, `violet`, `pink` or `graphite`. Status and codec colors don't change. |
| `UI_TEXT_SIZE` | `small`, `normal` (default) or `large`: text, buttons and tables scale together. |
| `UI_DENSITY` | `comfortable` (default) or `compact`: tighter rows and controls on wider screens; phones keep their tap targets. |
| `UI_CONTRAST` | `normal` (default) or `more`: darker secondary text and borders (lighter in dark mode). |
| `UI_MOTION` | `system` (default: follow the system's reduce-motion setting) or `reduce` (**Reduced**): no animations. |
| `NOTIFY_SECONDS` | How long a [notification](Web-UI#notifications) stays before it hides itself, in seconds. `8` (default); `0` = until you close it. Settings → Notifications. |
| `NOTIFY_ERRORS_STAY` | `1` (default): failed encodes, replaces and scans stay until you close them, whatever `NOTIFY_SECONDS` says. |
| `NOTIFY_EVENTS` | Which notifications to show, separated by spaces: `encodes`, `runs`, `replaces`, `scans`, `shares`, `cleanup`, `api` (API tokens about to expire, changes made through the API) (default: all of them); `none` = no notifications. |
| `HISTORY_KEEP_DAYS` | How many days the Status page's History shows results and finished replaces. Older entries are only hidden, nothing is deleted. `30` (default); `0` = always show. |

### Login

The account itself (user name, password hash) isn't in `config.env` but in `auth.json` in the data folder, see [Signing in](Web-UI#signing-in).

| Key | Meaning |
|---|---|
| `AUTH_PASSWORD_LOGIN` | `1` (default): sign in with user name and password; `0`: not, but only once [single sign-on](Web-UI#single-sign-on-oidc) has worked (until then it stays on). `webui.py --set-password` sets it back to `1`. Settings → Login & security. |
| `AUTH_OIDC_ENABLED` | `1`: offer single sign-on with an OpenID Connect provider. `0` (default) = off. |
| `AUTH_OIDC_NAME` | Provider name on the sign-in button ("Sign in with Pocket ID"). |
| `AUTH_OIDC_ISSUER` | The provider's issuer URL, exactly as its `/.well-known/openid-configuration` names it; `https` (plain `http` only for a provider on the same machine). |
| `AUTH_OIDC_CLIENT_ID`, `AUTH_OIDC_CLIENT_SECRET` | The client registered at the provider. The secret is write-only on the settings page and only kept for the issuer and client ID it was entered for; empty = public client (PKCE only). No `$`, quotes, backslashes or spaces in `config.env`; use the environment variable for other secrets. |
| `AUTH_OIDC_SCOPES` | `openid profile email` (default). Add `groups` to use allowed groups with Pocket ID or Authelia. |
| `AUTH_OIDC_ALLOWED_USERS`, `AUTH_OIDC_ALLOWED_GROUPS` | Who may sign in: user names, e-mail addresses or subject IDs (`*` = everyone the provider lets in), and groups from the `groups` claim, each separated by spaces. One of both is required. |
| `AUTH_OIDC_REDIRECT_URL` | Only behind a reverse proxy that changes the address: the full public URL of `/login/oidc/callback`. Empty = taken from the page's address. |
| `AUTH_SESSION_DAYS` | How long **Keep me signed in** lasts after you last used the web UI, in days. A tab that is only left open doesn't extend it. `30` (default); `0` = always only until the browser closes. |

### API

| Key | Meaning |
|---|---|
| `API_ENABLED` | `1` (default): answer [API](API) requests that carry a valid token; `0`: every `/api/` address answers 404 (tokens are kept). Also an environment variable, which wins. Settings → API. |
| `API_TRUSTED_PROXIES` | Addresses or networks of reverse proxies whose `X-Forwarded-For` header names the real client, for the allowed addresses of a token. Empty (default) = the connecting address counts. |

### Replacing originals

| Key | Meaning |
|---|---|
| `KEEP_ORIGINALS` | Default of **Keep the original** in the Replace panel: `1` (default) moves the original to `<output folder>/.replaced/`, `0` deletes it right after the replace. Each replace can still change it. |
| `KEEP_ORIGINALS_DAYS` | After how many days the originals that **Replace…** kept in `<output folder>/.replaced/` are deleted permanently (checked hourly while the web UI runs; `python3 encoding.py purge-originals [days]` does it on demand). `0` (default) = never. Originals whose replacement is missing, can't be checked or isn't confirmed by Plex are kept. See Status → Kept originals. |
| `RENAME_CODEC_TAGS` | Tag per codec for the name suggested by **Replace…**, as `codec=tag` pairs. Empty = `hevc=x265 av1=AV1 vvc=VVC h264=x264`. |
| `RENAME_LANGUAGES` | `1` = set the language tag of the suggested name from the encode's audio tracks and show **Fix language tags…** on the Files page; `0` (default) = keep the original's language words. See [Replacing originals](Replacing-Originals#language-tag). |
| `RENAME_LANG_MAIN` | Main language as an ISO 639-2 code, default `ger` (`deu` is the same). |
| `RENAME_LANG_MULTI` | Tag for audio in the main language plus another language, default `german.dl`. |
| `RENAME_LANG_ONLY` | Tag for audio in the main language only, default `german`. |
| `RENAME_LANG_OTHER` | Without audio in the main language: `none` (default) = no tag, `original` = the first audio track's language, e.g. `norwegian`. |
| `RENAME_LANG_SUBS` | Added when only the subtitles are in the main language, e.g. `subbed`; empty (default) = nothing. |
| `RENAME_LANG_TOKENS` | The language words to replace, separated by spaces; empty (default) = the built-in list. |
| `RENAME_QUALITY` | `1` (default) adds the encode's quality after the release group in the suggested name: `.rf20` for constant quality, `.avg2000` for average bitrate. `0` = off. |
| `RENAME_GROUP` | Optional: your release group, replacing the original one after the codec tag in the suggested name (e.g. `donm`). Empty = keep it. |
| `PLEX_URL`, `PLEX_TOKEN` | Optional: Plex server address(es) and token, so Plex is refreshed and checked after **Replace…**. See [Connecting Plex](Replacing-Originals#connecting-plex). Both are set under Settings → Plex. The token is write-only there: the page only shows whether one is set and never sends it to the browser, and a URL that names another server needs the token again. |
| `PLEX_PATH_MAP` | Optional: `worker path=Plex path` pairs separated by `;`, if Plex sees the library under other paths (e.g. Plex on the NAS). See [Plex sees other paths](Replacing-Originals#plex-sees-other-paths). |

## Environment variables

| Variable | Default | Meaning |
|---|---|---|
| `ENCODING_DATA_DIR` | the program folder (Docker: `/data`) | Where `config.env`, `encoding.db`, `queue/`, `logs/` etc. live |
| `ENCODING_DB_FILE` | `$ENCODING_DATA_DIR/encoding.db` | Database file. It must be on a local disk, not on a network share. |
| `WEB_HOST`, `WEB_PORT` | `127.0.0.1`, `7979` (Docker: `0.0.0.0` inside the container) | Address of the web UI; also `webui.py --host/--port` |
| `AUTH_PASSWORD_LOGIN`, `AUTH_OIDC_*` | not set | Override the login settings of the same name in `config.env` (the settings page then shows them locked). `AUTH_PASSWORD_LOGIN=1` turns the password login on whatever `config.env` says, `0` turns it off once single sign-on has worked. In Docker, set them under `environment:` in a `docker-compose.override.yml`, see [Single sign-on](Web-UI#single-sign-on-oidc). |
| `WORKER_ENABLED` | not set | Docker only: overrides `WORKER_ENABLED` from `config.env` (set to `0` by `docker-compose.hybrid.yml`) |

## Docker: `.env`

The folders Docker mounts into the container, the web UI's port and address, and the time zone are set in `.env` next to `docker-compose.yml`. See [Setup B, step 1](Setup-B-Docker#1-get-the-two-files-and-configure-the-paths); Setup C also sets `HOST_APP_DIR`, the native install folder.

## Built into the code

A few rules are constants in `encoding.py`: `HEVC_RE` (names that count as already H.265), `BAD_RELEASE_RE` (filtered release types), `VIDEO_EXTS` (scanned file extensions). The worker's retry timing is in the launchd plist (`ThrottleInterval`, 30 s) and `encode.sh` (5 minutes when the library, HandBrakeCLI or `config.env` is missing).
