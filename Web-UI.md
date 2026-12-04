The web UI runs at <http://127.0.0.1:7979> (in Docker always; natively when you installed it, see [Setup A, step 6](Setup-A-Native-macOS#6-install-the-web-ui-optional)). It works on desktop and on phones (see [On a phone](#on-a-phone)) and can be [installed as an app](#install-it-as-an-app). Light and dark mode follow your system; the button at the top right switches between system, light and dark (remembered by the browser). Hover over any icon button to see what it does. The ⓘ buttons next to page titles, section headings and settings explain them, with a link to the matching wiki page; on phones they open as a sheet from the bottom. It is tested in Chromium (Chrome, Edge), WebKit (Safari) and Firefox.

## Signing in

Every page needs a login. There is one account, with a user name and password.

- **First visit** (new installs, and existing ones after updating to 4.0): the web UI shows **Create the account**. Enter the **setup code**, then choose a user name and password (at least 8 characters). The code proves that you run the install: it is printed to the web UI's log when it starts (`docker compose logs encoding | grep "setup code"` in Docker, `logs/webui.log` or the terminal natively) and is in the file `.setup-code` in the data folder. It stays the same across restarts and is deleted once the account exists.
- **Signing in:** with **Keep me signed in** (on by default) the browser stays signed in for 30 days after its last visit (`AUTH_SESSION_DAYS`); without it, until the browser closes. Pages you open while signed out bring you back to them after signing in, and a page left open after its login ended (signed out elsewhere, new password) goes to the sign-in page by itself.
- **Settings → Login & security:** change the user name or password (both need the current password; a new password signs out every other device), **Sign out everywhere else**, **Sign out**. The person icon at the top right opens this page.
- **Locked out?** Every case (forgotten password, lost phone, single sign-on not working) is under [Locked out of the web UI](Troubleshooting#locked-out-of-the-web-ui).
- **Forgot the password?** On the machine running Handlebreaks: `python3 webui.py --set-password` in the install folder, or `docker compose exec encoding python3 webui.py --set-password` (Setup C: with `-f docker-compose.yml -f docker-compose.hybrid.yml`). It asks for a new password twice and signs out every device. See [Command line](Command-Line#web-ui-account).
- **Sign-in methods:** user name and password, and [single sign-on](#single-sign-on-oidc). The password login can only be turned off once single sign-on has worked, see below.

### API tokens

**Settings → API** creates and revokes the tokens other programs (e.g. a Homepage dashboard) use to read from Handlebreaks, shows when and from where each was last used, and lists every endpoint. See [API](API).

### Two-factor authentication

Protects the password login with a second factor: a 6-digit code from an authenticator app on your phone (Google Authenticator, 1Password, Authy, Bitwarden, Microsoft Authenticator …), so a stolen password alone isn't enough.

1. Settings → Login & security → **Set up two-factor authentication**.
2. Scan the QR code with the app, or add the key by hand (time-based, 6 digits, 30 seconds). On the phone itself, **open in the authenticator app** adds it directly.
3. Enter the code the app shows and your current password, then **Turn on**. Every other device has to sign in again.
4. Save the **10 recovery codes** shown once (password manager or printout). Each works once instead of a code, e.g. when the phone is lost. **New recovery codes** makes new ones and invalidates the old.

Signing in then asks for the code after the password; a code works only once. **Turn off** needs the password and a current code. Lost the phone and the recovery codes? On the machine running Handlebreaks, `python3 webui.py --disable-mfa` (Docker: `docker compose exec encoding python3 webui.py --disable-mfa`) turns it off. Single sign-on doesn't use it: there, the provider's own second factor applies.

### Single sign-on (OIDC)

Sign in with an OpenID Connect provider you already run, such as Pocket ID, Authelia, Authentik or Keycloak. The sign-in page then shows **Sign in with …**.

1. **Register Handlebreaks at the provider** as a client (Pocket ID: *OIDC Clients → Add*). The redirect (callback) URL is shown under Settings → Login & security, e.g. `https://handlebreaks.example.com/login/oidc/callback`. Behind a reverse proxy that changes the address, set **Redirect URL** (`AUTH_OIDC_REDIRECT_URL`) to the address the browser sees. Pocket ID can also limit the client to user groups.
2. **Enter the provider** under Settings → Login & security → Single sign-on: tick it, the provider's name (for the button), the **issuer URL** (the provider's address exactly as its `/.well-known/openid-configuration` names it, `https` only), **client ID** and **client secret** (leave the secret empty for a public client). The secret is write-only, like the Plex token: the page only shows whether one is set.
3. **Say who may sign in:** **Allowed users** (user names, e-mail addresses or subject IDs; `*` = everyone the provider lets sign in to this client) and/or **Allowed groups** (the `groups` claim; add the scope `groups` for Pocket ID and Authelia). Anyone else is refused, even with a valid account at the provider.
4. **Test connection** checks that the provider answers, that it supports the code flow with PKCE, and that it accepts the client ID and secret. Then **Save**, sign out, and sign in once with the new button.

**Turning the password login off:** once a sign-in with single sign-on has worked, **Sign in with user name and password** can be unticked (or `AUTH_PASSWORD_LOGIN=0` set). That signs out everyone signed in with the password. If single sign-on stops being set up (turned off, issuer or client changed, nobody allowed), the password login comes back by itself, so you can't lock yourself out. `AUTH_PASSWORD_LOGIN=1` as environment variable, or `python3 webui.py --set-password`, turns it on whatever the settings say. Changing the provider, the client or who may sign in ends the sessions made with single sign-on.

**With environment variables instead:** every setting above also works as an environment variable of the same name, which wins over the page (the fields then show its value and can't be edited). In Docker, put them into a `docker-compose.override.yml` next to `docker-compose.yml`:

```yaml
services:
  encoding:
    environment:
      AUTH_OIDC_ENABLED: "1"
      AUTH_OIDC_NAME: "Pocket ID"
      AUTH_OIDC_ISSUER: "https://id.example.com"
      AUTH_OIDC_CLIENT_ID: "…"
      AUTH_OIDC_CLIENT_SECRET: "…"
      AUTH_OIDC_SCOPES: "openid profile email groups"
      AUTH_OIDC_ALLOWED_GROUPS: "handlebreaks"
      # AUTH_PASSWORD_LOGIN: "0"           # only single sign-on, once it has worked
```

then `docker compose up -d`. Keep that file private: it holds the secret.

Signed in with single sign-on and no password account, Settings → Login & security can create one: a way in that doesn't depend on the provider.

More in [Security](Security).

## Files

All scanned videos as a folder tree with codec, resolution, bitrate, duration, size and status.

![The Files page: filters on the left, the Movies folder opened](images/web-ui-files.png)

- **Browsing:** folders load their content when opened, and only when you click them; every page load starts with all folders collapsed. **Collapse all** closes every open folder. Long lists show 100 subfolders (**Show more folders**) and 200 files (**Show more**) at a time, so the page stays fast with tens of thousands of files.
- **Colors:** codecs are color coded, green for optimized codecs (H.265, AV1, H.266), orange for all others. Every folder shows how many of its files are already optimized, with a green/orange bar and a percentage badge (green when the whole folder is optimized). Totals, the optimized share and the free space are at the top.
- **Sorting:** with the **Sort by** buttons at the top of the list (they stay visible while scrolling) or the column headers of an opened folder: file name, codec, resolution, bitrate, duration, size, date added, status. Each click cycles ascending, descending, off (default order by name). Folders follow the sort for size (folder size) and status (optimized share), otherwise they stay sorted by name; files without a value (not probed) come last.
- **Filters:** the panel left of the list (on phones, the **Filters** button opens it from the side). Every choice shows how many files it would give with the other filters, and applies with one click (on phones with **Show files**):
  - **Codec:** "Optimized codecs", "Other codecs", "Not probed", and under **Single codecs** each codec found. Several can be ticked; a file matches any of them.
  - **Status:** offered, queued, awaiting review, already optimized and the others. Several can be ticked.
  - **Added:** any time, the date filters set under [Settings → Pages](#settings) (by default the last 24 hours, 7 days and 30 days), or **Custom range…** with two dates. "Added" is when a scan first found the file, for older files their file date.
  - The search field above the list searches file and folder names (press Enter).

  Active filters show as chips above the list; × removes one, **Clear all** shows every file. With a filter active, the folders show how many of their files match. The ✕ in the panel (or the **Filters** button) hides it to give the list the whole width, and the page remembers that. On screens narrower than 1440 px it starts hidden until you show it, so the table keeps its room. **Default filters** (Settings → Files page) apply whenever the page opens, for example "Other codecs" and "Last 24 hours"; **Reset to default** returns to them.
- **Selecting and queueing:** tick files or whole folders (they don't need to be opened). To select several files at once, click the first, then Shift+click the last, or press on a checkbox and drag over the rows (this works for every list with checkboxes, also on the Status page). Then click **Queue for encoding**, optionally with another **Preset**; a folder queues all its files that match the active filters. The page doesn't reload: the folders you opened stay open, so you can go on and queue other files with another preset.
- **Rescanning:** the round-arrow button next to every file and folder scans just that file or folder again (re-reading it with ffprobe), e.g. to check a file after replacing it.
- **Markers:** the file being encoded shows the status **Encoding**, and an offered file whose last encode failed carries a red **Failed** marker until it is encoded successfully.
- **Replacing:** files awaiting review have a **Replace…** button (the arrows icon) and a bin to [delete the encode](Replacing-Originals#not-happy-with-an-encode) (optionally encoding the file again with another preset); a replace that waits for the worker has an **×** to cancel it. Ticked files can be replaced together with **Replace selected…**. While replaces are ongoing, a [progress bar](Replacing-Originals#progress) at the top of the page shows them. See [Replacing originals](Replacing-Originals).
- **Folder counts:** next to each folder name, how many of its files are offered, queued, waiting for review and failed.
- **Columns:** drag the edge of a column header to change its width, and use **Columns** (next to the sort buttons) to hide columns you don't need. One setting applies to all folders and is remembered in your browser. The table header stays visible while you scroll.

### Files on a phone

On a phone the page is laid out to show as many folders and files as possible:

- The totals are one line at the top instead of the cards.
- **Folders** take two lines: name and size, then the optimized bar, percentage and folder counts. The round-arrow button shows once a folder is open.
- **Files** take two lines: the name, then codec, resolution, bitrate, size and status. The status always stays on that line; if the values don't fit, they continue below each other next to it. Long names are shortened there: codecs ("HEVC", "AVC", "MPEG-4") and statuses ("To review", "Filtered", "Baseline"). **Already optimized** isn't repeated when the green codec badge says it. Files with an encode show Replace and the bin next to the name, and the bitrate before → after the encode.
- **Tap a file name** to show its duration and date added and the round-arrow button to scan it again.
- **Columns** (next to the sort buttons) hides values in the rows as well, e.g. the bitrate. Your phone remembers its own choice.
- The bar with the selected count, **Preset**, **Queue for encoding** and **Replace selected…** appears above the tab bar as soon as something is ticked.
- While you scroll through an open folder, the path of the open folders (e.g. **Shows › Northwind Station (2018) › Season 02**) stays below the header. Tap a folder in it to close that folder and jump back to it.

<img src="images/web-ui-files-phone.png" width="300" alt="The Files page on a phone, with a season opened">

## Status

The current encode with progress, fps and time left, and four tabs with live counts. Encodes in several steps get one bar per step: a 2-pass encode (average bitrate) shows **Pass 1 · Analysis** and **Pass 2 · Encoding**, a foreign-audio subtitle scan shows as its own step. The big number and the time left are then for the whole file. While the analysis pass runs, the time left is marked *about*: the encoding pass is assumed to take as long as the analysis; once the analysis is done, its real duration counts. Progress and counts update live every 3 seconds without reloading; the lists show 100 entries at a time and reload when the next file starts, when the open tab's count changes (e.g. an encode finished), when a replace moves on (e.g. Plex confirmed it) or on **Refresh**, so they stay fast with thousands of entries. Every row in every tab can be ticked (on phones, **All** next to the search box ticks them all), and lists sort by clicking a column header (on phones with the **Sort by** buttons): ascending → descending → off, remembered across pages and reloads. Every tab has a **search** box (words of the file name or folder). After ticking all entries shown, **Select all N matching** selects every entry of the tab, also the ones not loaded yet. The table header stays visible while you scroll. Column widths can be changed by dragging the edge of a column header (or with ←/→ when the edge has keyboard focus); each column keeps a minimum width, and a double-click on an edge or **Reset widths** in the **Columns** menu goes back to automatic widths. The **Columns** menu (next to the search box) hides columns you don't need; the file name always stays. Widths and columns are remembered per tab in your browser. The page also shows the [progress of a running scan](Scanning#progress) and when the next [automatic scan](Scanning#automatic-rescan) is due, and at the top the [progress of ongoing replaces](Replacing-Originals#progress).

![The Status page: the current encode and the Awaiting review tab](images/web-ui-status.png)

**Pausing:** **Pause** holds the running encode, and **Continue** lets it go on exactly where it stopped, without losing any progress. The worker follows within a few seconds. While paused, the encode keeps its memory and the source file stays open, and the Mac stays awake. Replace jobs go on. The speed and time left leave out the pause. If the worker is stopped or restarted while an encode is paused (e.g. a restart of the Mac or `docker stop`), the file starts over from the beginning at the next start, like any interrupted encode. Pausing needs a worker of version 4.11 or newer; one started by an older version shows no Pause button until its run ends.

**Stopping:** while a file encodes, **Stop, continue with next** ends it and goes on with the queue, and **Stop all** ends it and pauses the queue until **Resume**. The pause holds back the files that were left in the queue, and anything queued after them; the bar shows how many. If no files were left, or once you remove the held-back ones, there is no pause, and files you queue start right away. Both delete the partly encoded file; the file is offered again.

### Queue

Encoding and waiting entries in the order the worker encodes them, with their codec, resolution, bitrate and preset. Removed entries are hidden; while there are any, choose **Removed (N)** in the list filter to see them.

- **Reorder** waiting entries: drag the handle of a row, use the up/down arrows, or **Move to top** / **Move to bottom** for the ticked rows (not while a column sort is on).
- **Remove** entries: **Remove selected**, **Remove all waiting**.
- A divider marks where the **next run** starts. Entries of the run in progress stay where they are; moving one of them puts it and everything after it into a new batch, which a new worker run starts when the current run is finished. The list only shows the new places. Presets chosen when queueing are kept.

### Awaiting review

Finished encodes that wait for **Replace…**, also from earlier runs, with the encode's size (hover it for the original's size) and the space replacing the original saves (**Saved**, sortable; "larger" if the encode is bigger than the original). The line above the list sums it up for all entries of the tab: the originals' size, the encodes' size and how much replacing them all would save. The **Preset** column shows which preset each encode was made with, **Codec** and **Resolution** the original's, and **Bitrate** the original's bitrate followed by the encode's (estimated from its size), to help pick another preset for files you want to encode again. **Replace…** per entry, **Replace selected…** and **Replace all finished…**; see [Replacing originals](Replacing-Originals). A replace waiting for the worker shows "Replacing…" with an **×** to [cancel it](Replacing-Originals#cancelling-a-replace). An encode you don't like can be deleted (bin icon, or **Delete selected…**), optionally queueing the file again with another preset; see [Not happy with an encode?](Replacing-Originals#not-happy-with-an-encode)

### History

Every encode result (done, failed, stopped, missing, already exists) and every finished replace, newest first, filterable by result. **Bitrate** shows the original's bitrate from the last scan (for a replace: the bitrate of the file that replaced it), followed by the encode's while it is still in the output folder.

- With Plex connected, each replace shows whether Plex picked up the new file: **Plex ✓**, **Plex …** (still scanning) or **Plex ✗** (see [Replacing originals → Plex](Replacing-Originals#plex)).

- Failed or stopped files get **Queue again** (per row or for the selection; the file is queued with the preset it had).
- **Dismiss selected**, **Dismiss all shown** and **Dismiss** entries older than 1, 7 or 30 days only hide entries on this page. Nothing is deleted, a new result of the same file shows again, and a failed file keeps its Failed marker on the Files page until it is encoded successfully.
- Entries older than `HISTORY_KEEP_DAYS` (30 by default) are hidden automatically.
- **Delete history data…** forgets all results, dismissals and replace results and deletes finished batch files and logs of failed encodes (encoded files are not touched).

### Kept originals

The originals that **Replace…** kept in `.replaced/`, with size, date and the space the encode saved; the line above the list adds up their size and how much replacing them saved (recorded for replaces since version 3.13). Delete selected ones or all older than N days, permanently. A warning marks an original whose replacing file is no longer in the library or can't be checked (share not reachable), or that Plex didn't pick up ("Plex not updated"). Originals whose replacement is missing or can't be checked are not deleted unless you tick them and **Also when the replacement is missing**. With `KEEP_ORIGINALS_DAYS` they are deleted automatically, except those whose replacement Plex hasn't confirmed or that is missing.

### Status on a phone

- The current encode is one line at the top (percentage, file, time left and a thin progress bar) that stays visible while you scroll. For a 2-pass encode it shows the step instead of the file name, e.g. *Pass 2/2 · 27 %*, next to the whole file's percentage. The arrow next to it opens the full panel with fps, the position in the queue and the Stop buttons.
- The tabs are named shorter (**Review**, **Kept**) so all four fit. Above the list, one row holds **All** (ticks every entry shown), the search box and the **⋯** menu.
- The buttons for ticked entries (e.g. **Replace selected…**, **Dismiss selected**) appear in a bar at the bottom while something is ticked. The actions for the whole list (**Replace all finished…**, **Dismiss all shown**, **Dismiss older than…**, **Delete history data…**, **Remove all waiting**) are in the **⋯** menu, and so is **About this list**, the tab's explanation.
- There is no **Columns** menu, since entries show as cards.

## Stats

At the top, a **fun fact** about your library, a different one on every visit: how long it would take to watch everything, how high a stack of DVDs or floppy disks it would fill, how much encoding the rest could free, how long your free space lasts at the pace you add files, your biggest show, your favourite decade, the busiest day of your encoder, the biggest file, the oldest title and more. Runtimes over 6 hours and bitrates over 150 Mbit/s are treated as probe glitches and left out.

Key figures (optimized share, size still to optimize, median bitrates, free space) and charts of the distribution by codec (count and storage), bitrate, file size, resolution, library folder and status. Every chart has a table view, and hovering a bar shows its values.

**Free space** (on the Files page too) adds up the disks that hold your shares and the output folder, with a line per disk when there are several. Places on the same disk count once; a disk with less than 10 % free is marked. A share that isn't reachable is left out, because its empty mount point would show the local disk instead. Docker Desktop (macOS, Windows) can't tell the size of the disks behind the folders it shares, so there the card shows what a worker encoding on the host last saw (Setup C), with its time; without such a worker it is hidden.

![The Stats page: a fun fact, key figures and charts](images/web-ui-stats.png)

## Presets

Create, edit, import, export and delete HandBrake presets. See [Presets](Presets).

## Settings

The values from `config.env`, grouped by what they are for:

![Settings → Replace, with the ⓘ of a field open](images/web-ui-settings.png)

| Group | Page | What it holds |
|---|---|---|
| Library | **Shares & scans** | The [shares](Shares), each a card with its folder, name and preset, an **Initial scan** or **Full rescan** button and a delete button; automatic rescans and parallel ffprobe calls ([Scanning](Scanning)). |
| Encoding | **Encoding** | The default preset (with the preset each share uses), the output folder, and in Docker whether the container encodes. |
| Review & replace | **Replace** | The name **Replace…** suggests (codec tags, your release group, the quality), with an example that follows what you type; whether originals are kept and when kept ones are deleted ([Replacing originals](Replacing-Originals)). |
| Integrations | **Plex**, **Obsidian** | The Plex connection with **Test connection** ([Connecting Plex](Replacing-Originals#connecting-plex)); the notes folder. |
| Interface | **Appearance**, **Notifications**, **Pages** | Theme, mode (light or dark), accent color, text size, density, contrast, animations and the date format; [notifications](#notifications); the Files page's default and date filters and how long the Status page's History shows entries. |
| System | **About** | Version, how this install runs, HandBrakeCLI (here and on the worker), ffprobe, the data folder, settings file and database. |

Each key is described in [Configuration](Configuration). The ⓘ next to a setting's label explains it and names its `config.env` key and default; a dot marks a setting that differs from its default, and **Reset to default** sets it back. **Save** is enabled once something changed; while there are unsaved changes a bar with **Save** and **Discard** stays at the bottom of the screen, and leaving the page asks first. Folder fields show for each path whether it exists while you type. Values may use `$HOME`, but no other `$`, quotes or backslashes, because `config.env` is read by the shell. On a phone, **Settings** opens a list of all pages.

Under **Appearance**, a change shows right away while you choose, and **Discard** brings the saved look back. The mode there (light, dark or following the system) applies to every browser; the button at the top right changes it for one browser only, and the Appearance page then shows a note with **Follow this setting** to undo that.

**Themes:** besides **Modern** (the standard look, light or dark, in your accent color) there are two retro themes, each shown as a small preview in the picker:

- **Retro**, inspired by Windows ME: grey 3D buttons and frames, navy title bars, classic scroll bars with arrow buttons, segmented progress bars and framed chart bars.
- **Millennium**, inspired by Windows XP: a blue title bar, soft rounded buttons with an orange glow, blue task-pane headers, green block progress bars and blue scroll bars.

Both are light only and use their own colors, so **Mode** and **Accent color** are hidden while one of them is shown. **Use the chosen theme in this browser only** keeps the theme ticked in the picker for the browser you're using, e.g. Modern on the phone and Retro on the desktop; **Follow this setting** undoes it. Firefox draws the scroll bars only in the theme's colors, without the arrow buttons. The themes use Tahoma (and Trebuchet MS for titles) where it's installed, otherwise a similar system font.

![The Retro theme](images/web-ui-theme-retro.png)

![The Millennium theme](images/web-ui-theme-millennium.png)

Under **Pages**, **Files page**:
- **Default filters:** the codecs, statuses and date filter the Files page starts with. Nothing ticked shows all files. They apply to everyone using the web UI.
- **Date added filters:** the choices under "Added" on the Files page. Each has a label and a range: newer than an amount and/or older than another, in hours, days, weeks, months or years (months and years by the calendar). Examples: newer than 2 weeks ("Last 2 weeks"), newer than 3 months and older than 1 month ("1 to 3 months ago"), older than 1 year. An empty label is filled in from the range. The arrows change the order, the bin deletes a filter, **Add a filter** adds one. A default that uses a filter follows it when its range is changed. **Custom range…** with two dates is always offered on the Files page as well.

## On a phone

The web UI adapts to phones: the pages are in a tab bar at the bottom, the bar at the top shows the page's name, and on a page inside another one (a preset, a settings page) a back arrow leads to the page above it. Buttons and checkboxes react to a tap within at least 44 × 44 px, also on tablets and on a phone turned sideways, which get the wider layout. File lists use compact rows (see [Files on a phone](#files-on-a-phone) and [Status on a phone](#status-on-a-phone)), dialogs open from the bottom, text fields are large enough that the iPhone doesn't zoom in, and a tap anywhere in a row's checkbox cell ticks it. The **Status** tab shows how many files await review, and on phones a ring around its icon shows the progress of the current encode; **Files** shows a dot while a scan runs, and on phones a ring around its icon shows the [scan's progress](Scanning#progress) (on the computer, the same badges are on the tabs at the top, and the **Scanning** pill in the header shows the percentage).

### Install it as an app

On a phone, tablet or computer, Handlebreaks can be added to the home screen (or the dock) and then opens like an app: full screen without the browser's address bar, with its own icon, starting on the Status page.

- **iPhone and iPad (Safari):** Share → **Add to Home Screen**.
- **Android (Chrome):** menu → **Add to Home screen** (or **Install app**).
- **Chrome or Edge on a computer:** the install icon at the end of the address bar.

On Android, long-pressing the icon offers shortcuts to Status, Awaiting review and Files (right-click on a computer). The app follows the theme you choose with the button at the top right, also in the status bar. Pull down at the top of a page to refresh it: Status and Files refresh in place and keep what is ticked and which folders are open.

The home-screen icon is the amber logo on a dark tile in both light and dark mode: iOS can't take a separate dark icon from a web app and darkens it itself, which a dark tile survives. If you added Handlebreaks to your home screen before version 3.23, remove it and add it again to get the new icon.

When the address is `https` (or `localhost` on the computer itself), the app also keeps its styles and scripts, and shows a page of its own when the server can't be reached, e.g. the Mac is asleep or you are outside your network: **Handlebreaks isn't reachable**. It checks every few seconds and opens the page as soon as the server answers again. Over plain `http://<IP>:7979` browsers don't allow this part: the app still installs on iPhone and iPad, Android adds it as a shortcut, and an unreachable server shows the browser's error page. For `https` put a reverse proxy in front (see [Security](Security)). Pages and data are never kept on the device; the app always shows the server's current state.

### Tab bar while scrolling

On a phone, the tab bar at the bottom slides away while you scroll down, so together with the browser's hiding address bar almost the whole screen shows the list. Scrolling up a little, or reaching the top or the end of the page, brings it back. The selection bar of the Files page, notifications and the preset editor's **Save** bar move down with it.

## Notifications

Notifications pop up in the bottom right corner of any open page (above the tab bar on phones) when something happens in the background:

| Notification | When |
|---|---|
| Encode finished / failed | An encode of the worker finished or failed. Several at once are combined ("5 encodes finished"). |
| Run finished / interrupted | A worker run of two or more files finished (with a summary like "12 encoded, 1 failed"), or was interrupted because a share or the output folder went offline (with how many files went back into the queue). Also comes when the run ended while the web UI wasn't running. |
| Replaced / Replace failed | A replace job was done or failed. A bulk replace becomes one notification ("8 files replaced"). |
| Plex not updated | Plex didn't pick up a replaced file (see [Replacing originals → Plex](Replacing-Originals#plex)). Part of the "Replaces" kind in Settings → Notifications. |
| Scan finished / New files found / Scan failed | A manual scan finished, any scan found new files to encode (the link opens the Files page filtered to the last 24 hours, even if that isn't one of your date filters), or a scan failed. Automatic scans that found nothing new stay quiet. |
| Not reachable / Reachable again | A share or the output folder went offline or came back. |
| Old originals deleted | Kept originals were deleted automatically (`KEEP_ORIGINALS_DAYS`). |

- Each notification links to where it happened (the arrow icon) and can be closed right away (×).
- Otherwise it hides after `NOTIFY_SECONDS` (8 by default), with a bar at its bottom running down until then. Hovering the notifications holds them. Errors stay until you close them (`NOTIFY_ERRORS_STAY`).
- Up to four show at once (three on phones). More wait behind a **+N more** chip and move up as others go; their time only starts once they show. The chip shows all of them, and then turns into **Show fewer**.
- **Clear all notifications** below them closes all of them at once, waiting ones too.
- Notifications on screen stay when you switch pages or reload (in the same tab), with the time they had left.
- Pages opened later show what happened in the last 24 hours since a page of the web UI was last open in that browser. With several tabs open, each notification appears in only one of them.
- Your own actions (queueing, removing, deleting) aren't notified, since the page confirms them right away.
- **Settings → Notifications** chooses which kinds to show (`NOTIFY_EVENTS`).
