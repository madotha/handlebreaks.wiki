Handlebreaks has a JSON API for other programs: dashboards such as [Homepage](https://gethomepage.dev), scripts, or your own tools. Version 1 (Handlebreaks 4.2) reads: the current encode, queue, library, encodes awaiting review, history, presets, statistics, notifications, failure logs and system information. Queueing, scanning and other changes come in later versions.

Nothing works without a **token**, and a token can only do what its **scopes** allow.

## Quick start

1. **Settings → API → New token**: give it a name, pick **Dashboard (read-only)** (or single scopes), optionally limit it to the address of the program that uses it, enter your password, **Create token**.
2. Copy the token (`hb_…`). It is shown only once.
3. Call the API with it:

```bash
curl -H "Authorization: Bearer hb_xxxxxxxx_…" http://127.0.0.1:7979/api/v1/summary
```

Without the web UI (e.g. on a headless setup): `python3 webui.py --create-token Homepage --scopes dashboard --allow 192.168.1.20` prints a token (Docker: `docker compose exec encoding python3 webui.py …`). See [Command line](Command-Line#api-tokens).

The page **Settings → API → Reference** lists every endpoint with its scope; `GET /api/v1/openapi.json` is the complete OpenAPI 3.1 description (needs a token).

## Homepage

A `customapi` widget showing the current encode, the queue, encodes to review and the space saved. Create a token with **Dashboard (read-only)** and, if Homepage runs on another machine or container, limit it to Homepage's address (the token list shows where a token was last used from).

```yaml
- Handlebreaks:
    icon: http://<host>:7979/static/icons/icon-192.png
    href: http://<host>:7979/status
    description: H.265 encoding
    widget:
      type: customapi
      url: http://<host>:7979/api/v1/summary
      refreshInterval: 15000
      headers:
        Authorization: Bearer hb_xxxxxxxx_…
      mappings:
        - field: encoding.percent
          label: Encoding
          format: percent
        - field: queue.waiting
          label: Queued
        - field: review.waiting
          label: To review
        - field: saved.bytes
          label: Saved
          format: bytes
```

Homepage calls the API from its own server, so the token never reaches a browser. If Homepage runs in Docker on the same machine, use the host's address (e.g. `http://host.docker.internal:7979` on Docker Desktop) and `WEB_BIND` must allow it (see [Security](Security)).

## Scopes

| Scope | Allows |
|---|---|
| `status:read` | Current encode, worker state, offline shares, scans; `/summary` |
| `queue:read` | The queue with order, preset and state |
| `library:read` | Shares (without their paths), folders and files with codec, resolution, bitrate and status |
| `review:read` | Encodes awaiting review, the history, the state of replace jobs |
| `presets:read` | Presets with all their settings |
| `stats:read` | Statistics of the library and of the space saved |
| `events:read` | The notification feed |
| `system:read` | Versions, HandBrakeCLI, free space in the output folder (no paths or settings) |
| `logs:read` | HandBrake's logs of failed encodes |

Ready-made sets in the token form: **Dashboard (read-only)** = `status:read queue:read review:read stats:read system:read`; **Read everything** = every scope above. No scope reaches tokens, the account, settings or secrets (Plex token, OIDC secret, passwords).

## Tokens

### How a request authenticates
- **Only** `Authorization: Bearer <token>`. No query-string tokens (they end up in logs and browser history), no cookies: the web UI's session is **not** accepted on `/api/`, so cross-site requests (CSRF) can't reach it, and the API needs no CSRF token.
- A request without valid authentication never gets data: **401** with `WWW-Authenticate: Bearer realm="Handlebreaks"`. This includes `GET /api/v1/openapi.json`.
- The web UI's own pages keep using their session; they don't call the API.

### Token format and storage
- Format: `hb_<id>_<secret>`; `id` = 8 characters (lower-case base32, public, used for lookup and shown in the UI), `secret` = 43 characters (256 random bits, base64url). Example: `hb_k3m9q2xa_Jw9…`. The `hb_` prefix lets secret scanners (GitHub, gitleaks) recognize leaked tokens.
- Stored in `api-tokens.json` in the data folder (file mode 0600, written via temp file + rename, gitignored and excluded from the Docker build context) as:

```json
{"tokens": [{"id": "k3m9q2xa", "name": "Homepage", "hash": "<sha256 of the whole token, hex>",
  "scopes": ["status:read", "queue:read", "review:read", "stats:read", "system:read"],
  "allowed": ["192.168.1.20/32"], "created": "2026-11-05T15:00:00+01:00", "created_by": "admin",
  "expires": "2027-02-03T15:00:00+01:00", "last_used": "…", "last_address": "192.168.1.20", "revoked": null}]}
```

- Only the SHA-256 hash is kept: the secret has 256 bits of entropy, so a slow password hash isn't needed, and lookups stay fast. The check finds the entry by `id`, then compares hashes with `hmac.compare_digest`.
- `last_used` and `last_address` are written at most once a minute per token (no disk write per request).
- Revoked tokens stay in the file with `revoked` set (for the activity page) and are removed 30 days later.

### Lifecycle
- **Create**: Settings → System → API → **New token** (web UI) or `webui.py --create-token` (command line on the machine). The web UI asks for the password again (plus the two-factor code if it is on); a signed-in single sign-on user instead needs a sign-on within the last 10 minutes (otherwise the page sends them through the provider again). A stolen browser session alone can't create tokens.
- **Fields**: name (required, unique, 1–64 characters), scopes (at least one), expiry (30, 90 = default, 365 days or never), allowed networks (optional).
- **Shown once**: the complete token appears only in the response to its creation, with a copy button and the hint that it can't be shown again. Afterwards the UI shows name, `hb_<id>_…`, scopes, created, expires, last used and from where.
- **Edit**: name and allowed networks can change; scopes and expiry can't (create a new token instead, so a token never silently gains rights).
- **Revoke** one token, or **Revoke all**. Takes effect immediately.
- **Expiry**: an expired token answers 401 like an unknown one. The settings page marks tokens expiring within 14 days, and a notification (group **API tokens about to expire**) is raised once 7 days before.
- **Limits**: at most 50 active tokens.
- Changing the account password or "Sign out everywhere else" does **not** revoke tokens (they are separate credentials); the page says so, and **Revoke all** sits next to them.

### Allowed networks per token
- Optional list of addresses or CIDR ranges (IPv4 and IPv6), e.g. `192.168.1.20/32`, `172.18.0.0/16`. Empty = any address.
- Checked against the TCP peer address (`REMOTE_ADDR`). `X-Forwarded-For` is ignored unless `API_TRUSTED_PROXIES` lists the proxy's address; then the rightmost untrusted address of the header counts.
- A token used from another address: **403** `address_not_allowed` (after the hash check, so it doesn't reveal whether the token exists), plus an entry on the activity page.
- Docker note in the docs: a client in another container usually reaches Handlebreaks from the Docker network's gateway or its container address; the activity page shows which address to allow.

### Command line (on the machine, like `--set-password`)
```
python3 webui.py --create-token NAME --scopes status:read,queue:read [--expires 90|30|365|never] [--allow 192.168.1.0/24]
python3 webui.py --list-tokens
python3 webui.py --revoke-token ID   # or: --revoke-token all
```
`--create-token` prints the token once on stdout (nothing else on stdout, so scripts can capture it). Docker: prefix with `docker compose exec encoding`.

### Switching the API off
- `API_ENABLED` in `config.env` (Settings → System → API) or as environment variable (wins). Default **1**, but without a token nothing is reachable. `0`: every `/api/` URL answers 404 as if it didn't exist; tokens are kept.

### Transport
- Handlebreaks serves plain HTTP. Tokens sent over a network without HTTPS can be read by anyone on the path. The docs and the token page say so; recommended: a reverse proxy with HTTPS, a VPN, or keeping the API on the host/Docker network (Homepage on the same machine).
- CORS: no `Access-Control-Allow-Origin` header, so browsers on other sites can't read API responses. Homepage calls the API from its server and doesn't need CORS.

## Conventions

### Base URL and versioning
- Every endpoint lives under `/api/v1/`. Behind a reverse proxy with a subpath, the prefix follows it (`/handlebreaks/api/v1/`).
- **Within v1, only additive changes**: new endpoints, new optional parameters, new response fields, new scopes, new error codes. Clients must ignore fields they don't know.
- **Breaking changes** (removing or renaming a field, changing its type or meaning, a parameter becoming required) only come with `/api/v2/`. v1 then stays available for at least one MAJOR release of Handlebreaks and answers with the header `Deprecation: true` plus `Sunset: <date>`; the changelog announces it.
- `GET /api/v1/` reports `api_version` (`"1.<minor>"`, raised with every addition) and `handlebreaks_version`.

### Format
- Requests and responses are JSON (`application/json; charset=utf-8`). Version 1 only reads (`GET`); writing comes in a later version.
- Field names are `snake_case`. Missing values are `null`, never left out (a client can rely on every documented field being there).
- **Times**: ISO 8601 with the server's UTC offset, e.g. `"2026-11-05T14:20:00+01:00"`. Stored times only have minutes; seconds are then `00`.
- **Sizes** in bytes, **bitrates** in bit/s, **durations** in seconds (numbers, not strings); percentages as numbers 0–100.
- **File keys** identify every file, as everywhere in Handlebreaks: `share<N>/<path in the share>`, e.g. `share2/Northwind Station (2018)/Season 02/Northwind.Station.S02E01.mkv`. Because they contain slashes, keys travel in the query string (`?key=…`, URL-encoded) or in the request body, never in the path.
- Responses are gzip-compressed when the client sends `Accept-Encoding: gzip` (as the web UI already does).

### Lists and paging
- Lists answer `{"items": [...], "total": <n>, "next": <cursor or null>}`.
- `limit` (default 100, maximum 500) and `cursor` (opaque string from `next`). A cursor is valid for 10 minutes; an expired or foreign cursor gets **400** `invalid_cursor`.
- Sorting where offered: `sort=<field>` and `dir=asc|desc`, the same fields the web UI sorts by.

### Errors
Every error has the same shape and a stable machine-readable `code`:

```json
{"error": {"code": "missing_scope", "message": "This token lacks the scope queue:write.", "details": {"scope": "queue:write"}}}
```

| HTTP | `code` | When |
|---|---|---|
| 400 | `invalid_request`, `invalid_cursor`, `invalid_json` | Malformed parameters or body |
| 401 | `unauthenticated` | No token, unknown, expired or revoked token (always the same message: the response never tells which) |
| 403 | `missing_scope` | The token lacks the scope; `details.scope` names it |
| 403 | `address_not_allowed` | The token is restricted to other network addresses |
| 404 | `not_found` | Unknown endpoint, key, preset, job, or the API is turned off (`API_ENABLED=0`) |
| 405 | `method_not_allowed` | |
| 409 | `conflict` | The state doesn't allow it (file already queued, replace already running, scan running); `details.reason` |
| 413 | `too_large` | Body over 1 MB, or more than 5,000 keys in one request |
| 415 | `unsupported_media_type` | Write request without JSON |
| 422 | `validation_failed` | Well-formed but invalid input; `details.fields` maps field → problem, `details.items` lists the rejected keys with reasons |
| 429 | `rate_limited` | Too many requests; header `Retry-After` (seconds) |
| 500 | `internal_error` | Unexpected; the message never contains paths, secrets or stack traces (those go to the log with a request id) |
| 503 | `unavailable` | E.g. the database is locked by a running migration; `Retry-After` |

Every response carries `X-Request-Id` (also written to the log next to any error), so a problem report can name it.

### Rate limits
- Per token, sliding window: **120 read requests per minute**, **20 write requests per minute**.
- Every response carries `RateLimit-Limit`, `RateLimit-Remaining` and `RateLimit-Reset` (IETF draft headers).
- Failed authentication (401) is counted per client address, like the sign-in page: after 10 failures within 15 minutes each further attempt waits longer (up to 15 minutes). A slowed-down address gets 429 even with a valid token, so guessing can't be combined with a working one.
- The limits are in memory: a restart resets them.



## Endpoints

Common objects, used in several responses:

**File** (`library:read` and wherever a file appears)
```json
{"key": "share2/Northwind Station (2018)/Season 02/Northwind.Station.S02E01.1080p.WEB.h264-NTB.mkv",
 "share": {"number": 2, "name": "Shows"},
 "folder": "Northwind Station (2018)/Season 02", "name": "Northwind.Station.S02E01.1080p.WEB.h264-NTB.mkv",
 "size": 2147483648, "added": "2026-10-30T21:14:00+01:00",
 "video": {"codec": "h264", "codec_name": "H.264 (AVC)", "optimized": false, "width": 1920, "height": 1080,
           "resolution": "1080p", "duration": 2712.4, "bitrate": 6334000},
 "probe": {"probed": "2026-10-31T02:10:00+01:00", "error": null},
 "status": "offer", "status_label": "Offered", "last_result": {"status": "FAIL", "at": "…"}}
```
- `status` is one of `offer`, `queued`, `waiting` (encoded, awaiting review), `h265` (already optimized), `bad` (filtered release type), `skipped`, `baseline`; `optimized` is true for HEVC, AV1 and VVC; `video` fields are `null` until the file was probed; `last_result` is `null` without one.

**Preset reference**: `{"id": "1080p-x265", "name": "1080p x265 (Ger/Eng) RF20"}`; `null` means the share's (or default) preset.

### `GET /api/v1/`: any valid token
```json
{"api_version": "1.0", "handlebreaks_version": "4.2.0",
 "token": {"id": "k3m9q2xa", "name": "Homepage", "scopes": ["status:read", "…"], "expires": "…"},
 "docs": "/api/v1/openapi.json"}
```

### `GET /api/v1/summary`: `status:read`
One flat object for dashboards (Homepage's `customapi` widget maps fields by dotted path). Fields of scopes the token lacks are `null` (so one dashboard token with `status:read` alone still works; with `queue:read`, `review:read`, `stats:read` the numbers fill in).
```json
{"encoding": {"active": true, "file": "Northwind.Station.S02E03.mkv", "percent": 41.2, "fps": 38.5,
              "eta_seconds": 1260, "position": 3, "of": 12},
 "worker": {"state": "encoding", "paused": false},
 "queue": {"waiting": 9, "next_run": 4},
 "review": {"waiting": 5, "saved_bytes": 9126805504},
 "history": {"done_24h": 7, "failed_24h": 1},
 "library": {"files": 70312, "optimized_percent": 38.4, "to_encode": 41022},
 "saved": {"bytes": 1849267937280},
 "offline": [], "scanning": false}
```
- `worker.state`: `encoding`, `idle`, `paused` (after Stop all, batches waiting), `waiting` (share offline, HandBrakeCLI missing or not readable: see `/status`), `off` (Docker with `WORKER_ENABLED=0` and no native worker running).

### `GET /api/v1/status`: `status:read`
```json
{"current": {"file": {…File…}, "position": 3, "of": 12, "percent": 41.2, "fps": 38.5, "eta_seconds": 1260,
             "started": "2026-11-05T14:02:00+01:00", "preset": {…}},
 "worker": {"state": "encoding", "paused": false, "stoppable": true,
            "waiting_for": null},
 "offline": [{"share": {"number": 1, "name": "Movies"}, "since": "…"}],
 "scan": {"running": false, "label": null, "started": null, "last_finished": "…"},
 "replaces": {"waiting": 0, "moving": 0, "checking": 0}}
```
- `current` is `null` while nothing encodes. `waiting_for` = `{"kind": "offline"|"denied"|"handbrake", "share": {…}|null, "error": "…"}` while the worker waits (the web UI's banner).

### `GET /api/v1/queue`: `queue:read`
Parameters: `state` (`waiting`, `encoding`, `removed`; default all three), `q` (words in the key), `limit`, `cursor`, `sort` (`order` = default, `file`, `codec`, `resolution`, `bitrate`, `preset`, `state`), `dir`.
```json
{"items": [{"position": 3, "state": "encoding", "run": true, "file": {…File…}, "preset": {…}|null},
           {"position": 4, "state": "waiting", "run": true, "file": {…}, "preset": null}],
 "total": 12, "next": null}
```
- `position` = the worker's order; `run` = part of the current worker run (false: starts with the next run).

### `GET /api/v1/shares`: `library:read`
```json
{"items": [{"number": 2, "name": "Shows", "reachable": true, "preset": {…}|null, "files": 31877,
            "last_scan": "…", "optimized_percent": 41.0}], "total": 2, "next": null}
```
Paths of the shares are **not** included (they reveal the host's layout and aren't needed by clients).

### `GET /api/v1/folders?path=`: `library:read`
One level of the tree, like the Files page. `path` = `share<N>` or `share<N>/<folder>`; empty = the shares.
Parameters: the file filters of `/files` (counts then follow them), `limit`, `cursor`.
```json
{"path": "share2/Northwind Station (2018)",
 "folders": [{"path": "share2/Northwind Station (2018)/Season 02", "name": "Season 02", "files": 10,
              "size": 21474836480, "optimized": 2, "unknown": 0, "other": 8,
              "states": {"offered": 6, "queued": 1, "to_review": 1, "failed": 0}}],
 "files": {"items": [{…File…}], "total": 0, "next": null}}
```
- A `path` that isn't inside a share gets 404 (no `..`, no absolute paths; it is only ever matched against keys in the database, never opened on disk).

### `GET /api/v1/files`: `library:read`
Search across the library. Parameters (all optional, combined with AND; repeatable ones as `codec=h264&codec=mpeg4`):
- `path`: limit to a share or folder (recursive)
- `q`: words in the key (case-insensitive, every word must match)
- `codec`: codec names, `unknown`, `group:good`, `group:other`
- `status`: `offer`, `queued`, `waiting`, `h265`, `bad`, `skipped`, `baseline`
- `added`: a range spec as on the Files page (`24h`, `7d`, `3m-1m`, `-1y`) or `added_from` / `added_to` (dates, `YYYY-MM-DD`)
- `min_size`, `max_size`, `min_bitrate`, `max_bitrate`, `resolution` (`4K`, `1440p`, `1080p`, `720p`, `576p`, `480p`, `SD`)
- `sort` (`name`, `codec`, `resolution`, `bitrate`, `duration`, `size`, `added`, `status`), `dir`, `limit`, `cursor`
- `facets=1` adds per-choice counts (`{"codec": {"h264": 812, …}, "status": {…}, "added": {…}}`), each counted with the other filters, like the Files page's filter panel.

Answer: a list of File objects.

### `GET /api/v1/file?key=`: `library:read`
One File, plus `queue` (`{"position", "state", "preset"}` or `null`), `encode` (`{"name", "size", "bitrate", "finished", "preset"}` while an encode waits in the output folder, else `null`) and `history` (the file's last 20 History entries).

### `GET /api/v1/review`: `review:read`
Awaiting review: files with a finished encode in the output folder.
Parameters: `q`, `sort` (`file`, `preset`, `codec`, `resolution`, `bitrate`, `size`, `saved`, `finished`), `dir`, `limit`, `cursor`.
```json
{"items": [{"file": {…File…}, "encode": {"name": "Northwind.Station.S02E01.1080p.WEB.x265-NTB.rf20.mkv",
            "size": 734003200, "bitrate": 2165000, "finished": "…", "preset": {…}},
            "saved_bytes": 1413480448, "saved_percent": 65.8,
            "replace": null}],
 "total": 5, "next": null, "saved_bytes": 9126805504}
```
- `replace` = `{"id", "state": "waiting"|"moving"|"checking"}` while a replace job for the file is open.

### `GET /api/v1/history`: `review:read`
Parameters: `status` (`OK`, `FAIL`, `STOPPED`, `MISSING`, `EXISTS`, `REPLACED`), `q`, `since` (time), `include_dismissed=1`, `sort` (`at`, `file`, `status`), `dir`, `limit`, `cursor`.
```json
{"items": [{"at": "…", "status": "FAIL", "file": {…File…}, "can_retry": true, "log": "f-20261105-140211"},
           {"at": "…", "status": "REPLACED", "file": {…}, "replaced_by": {…File…}, "plex": "ok"|"pending"|"scanning"|"failed"|"skipped"|null}],
 "total": 214, "next": "…"}
```
- `log`: id of the HandBrake log for FAIL entries (see Logs), `null` if there is none.
- History is limited by `HISTORY_KEEP_DAYS` like the web UI, unless `since` asks for older entries.

### `GET /api/v1/replace/{id}`: `review:read`
The state of one replace job: `{"id", "file", "new_name", "keep_original", "state": "waiting"|"moving"|"checking"|"done"|"failed"|"cancelled", "message", "plex", "finished"}`. 

### `GET /api/v1/presets` and `GET /api/v1/presets/{id}`: `presets:read`
List: `{"items": [{"id", "name", "default": true|false, "used_by_shares": [2], "summary": {"encoder": "x265_10bit", "quality": "rf20", "container": "mkv", "resolution_limit": "1920x1080", "audio": ["ger: AAC stereo", "eng: passthru"]}, "compatible": true, "notes": []}]}`.
One preset: the same plus `"handbrake": {…}`, the complete HandBrake export (`PresetList[0]`) as stored, so a client can see every setting. `compatible`/`notes` come from the same check as the preset editor (settings the encoding HandBrakeCLI ignores).

### `GET /api/v1/stats`: `stats:read`
```json
{"library": {"files": 70312, "size": 211106232532992, "optimized_files": 27020, "optimized_size": 81064793292800,
             "codecs": {"h264": 39871, "hevc": 26840, "unknown": 98, "…": 0},
             "statuses": {"offer": 41022, "h265": 26840, "…": 0},
             "resolutions": {"4K": 1203, "1080p": 41552, "…": 0}},
 "encodes": {"total": 2140, "failed": 37, "per_day": [{"date": "2026-11-04", "ok": 14, "failed": 1}]},
 "saved": {"bytes": 1849267937280, "replaced_files": 1980},
 "kept_originals": {"files": 12, "size": 24696061952}}
```
`per_day` covers the last 30 days. Every number is the same as on the Stats page.

### `GET /api/v1/events?after=<id>`: `events:read`
The notification feed (the same events as the web UI's popups, kept 7 days).
```json
{"items": [{"id": 9182, "at": "…", "kind": "encode_fail", "group": "encodes", "level": "error",
            "title": "Encode failed", "file": {"key": "…", "name": "…"}, "detail": "HandBrakeCLI exit 3"}],
 "last_id": 9182}
```
- Without `after`: only `last_id` (start of polling). `kind` is one of `encode_ok`, `encode_fail`, `run_done`, `run_interrupted`, `replace_done`, `replace_failed`, `plex_failed`, `scan_new`, `scan_done`, `scan_failed`, `offline`, `online`, `purge` and `api_token_expiring`. Unlike the popups, the feed isn't filtered by `NOTIFY_EVENTS`.

### Logs: `logs:read`
- `GET /api/v1/logs/failures` → `{"items": [{"id": "f-20261105-140211", "at": "…", "file": {"key", "name"}|null, "size": 48213}]}`, newest first, the HandBrake logs of failed encodes (`logs/fail-*.log`).
- `GET /api/v1/logs/failures/{id}` → `text/plain` (UTF-8, at most the last 2 MB). Only files matching `fail-<YYYYMMDD-HHMMSS>.log` inside `logs/` are reachable; the id is checked against that pattern, never used as a path.
- Since 4.2.0 the first line of each failure log is `# Handlebreaks: <key>`, so a log names its file. Older logs are matched to a FAIL result within 2 minutes of their time; `file` is `null` if none fits.

### `GET /api/v1/system`: `system:read`
```json
{"handlebreaks_version": "4.2.0", "api_version": "1.0",
 "mode": "docker-ui-native-worker",
 "handbrake": {"here": "1.11.2", "worker": "1.11.2", "worker_platform": "macOS"},
 "ffprobe": true, "python": "3.13.5",
 "output_folder": {"reachable": true, "free_bytes": 1294018101248, "total_bytes": 7999995002880},
 "shares": [{"number": 2, "name": "Shows", "reachable": true}],
 "uptime_seconds": 61234}
```
- `mode`: `native`, `docker`, `docker-ui-native-worker`. No paths, no settings values, no environment variables.

## Troubleshooting

| Answer | Check |
|---|---|
| 401 `unauthenticated` | The header must be exactly `Authorization: Bearer hb_…`; the token may be revoked or expired (Settings → API shows its state) |
| 403 `missing_scope` | `details.scope` names the scope the token lacks; create a token with it (scopes can't be added to an existing token) |
| 403 `address_not_allowed` | The token is limited to other addresses. The token list shows the address it was last used from; behind a reverse proxy set `API_TRUSTED_PROXIES` |
| 404 for everything | `API_ENABLED` is 0 (Settings → API), or the URL lacks `/api/v1/` |
| 429 `rate_limited` | Wait `Retry-After` seconds; a dashboard needs at most one call every few seconds |

See also [Security](Security#api).
