The web UI runs at <http://127.0.0.1:7979> (in Docker always; natively when you installed it, see [Setup A, step 6](Setup-A-Native-macOS#6-install-the-web-ui-optional)). It works on computers, tablets and phones (see [On a phone](#on-a-phone)) and can be [installed as an app](#install-it-as-an-app). It is tested in Chromium (Chrome, Edge), WebKit (Safari) and Firefox.

Hover over any icon button to see what it does. The ⓘ buttons next to page titles, headings and settings explain them, with a link to the matching wiki page; on phones they open as a sheet from the bottom.

## Sidebar

The sidebar at the left leads to the five pages: **Files**, **Status**, **Stats**, **Presets** and **Settings**. The number on **Status** is how many finished encodes await review, a dot on **Files** means that a scan is running.

- **Library:** how much of each share is optimized (by number of files). A click on a share opens its files.
- **Running encode:** its progress, file, time left and speed, on every page but Status, which shows it itself. A click opens Status.
- **Bottom row:** your user name opens the account menu with **Login & security** and **Sign out**. The button next to it switches between the system's mode, light and dark for this browser. The last one collapses the sidebar to a bar of icons, and expands it again.
- **Width:** drag the sidebar's edge. Dragging it far to the left collapses it, a double-click on the edge brings back the normal width. With the keyboard, ←/→ change the width while the edge has the focus.

Collapsed, the names of the pages show when you hover over the icons, and a ring shows the running encode's progress. Below a window width of 1280 pixels the sidebar starts collapsed; on tablets held upright and other narrow windows it always is, so the page keeps its room. Each browser remembers width and state. On phones a [tab bar at the bottom](#on-a-phone) takes its place.

## Signing in

Every page needs a login. There is one account, with a user name and password.

- **First visit** (new installs, and existing ones after updating to 4.0): the web UI shows **Create the account**. Enter the **setup code**, then choose a user name and password (at least 8 characters). The code proves that you run the install: it is printed to the web UI's log when it starts (`docker compose logs encoding | grep "setup code"` in Docker, `logs/webui.log` or the terminal natively) and is in the file `.setup-code` in the data folder. It stays the same across restarts and is deleted once the account exists.
- **Signing in:** with **Keep me signed in** (on by default) the browser stays signed in for 30 days after you last used the web UI (`AUTH_SESSION_DAYS`); without it, until the browser closes. A tab that is only left open doesn't extend this, using the pages does. Pages you open while signed out bring you back to them after signing in, and a page left open after its login ended (signed out elsewhere, new password) goes to the sign-in page by itself.
- **Settings → Login & security:** change the user name or password (both need the current password; a new password signs out every other device), **Sign out everywhere else**, **Sign out**. Your user name at the bottom of the [sidebar](#sidebar) opens a menu with this page and **Sign out**; on phones it is below the list of settings pages.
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

All scanned videos: the folders at the left, the content of the chosen folder at the right, with codec, resolution, bitrate, duration, size, date added and status per file.

![The Files page: the folder list, and a series with its seasons](images/web-ui-files.png)

The line at the top shows the number of videos, their size, how much of it is optimized, the free disk space and the last scan.

**Colors:** green is optimized (H.265, AV1, H.266), orange is every other codec, gray hasn't been read yet. Each folder has a bar in these colors and the share of its files that are optimized.

### Folders

- The **arrow** shows a folder's subfolders, the **box** ticks the whole folder, and its **name** shows it at the right. A dash in the box and a number mean that some files in it are ticked.
- At the right, a folder shows its subfolders and the files directly in it. **Include subfolders** lists all files below it instead.
- Drag the edge of the folder list to change its width (double-click: normal width). The arrow at its top hides it, **Folders** brings it back. On tablets held upright and in other narrow windows **Folders** opens it from the side.
- **Keyboard:** Tab into the list, then ↑/↓ move, → and ← open and close subfolders, Space ticks, Enter shows the folder. Typing the first letters of a name jumps to it.
- Every folder has its own address, with its filters and sorting, so you can bookmark it and use the browser's Back button.
- Long lists show 100 subfolders (**Show more folders**) and 200 files (**Show more**) at a time.

### Search and filters

The search field finds a part of a file or folder name while you type, in the open folder and everything below it. **Filters** opens a panel above the list. Each choice shows how many files it would give with the other filters, and applies at once (on phones with **Show files**):

![The filter panel with two active filters](images/web-ui-files-filters.png)

- **Codec:** **Not optimized**, **Optimized**, **Not probed** or single codecs. With several ticked, a file matches any of them.
- **Status:** offered, queued, awaiting review, already optimized and the others. Several can be ticked.
- **Added:** any time, the date filters set under [Settings → Pages](#settings) (by default the last 24 hours, 7 days and 30 days), or **Custom range** with two dates. "Added" is when a scan first found the file; for files from a share's first scan it is the file's date.

**Keep open** opens the panel whenever you open the page in this browser. Active filters show as chips above the list: × removes one, **Clear all** all of them.

Filters apply to the whole library. While any are active, only folders with a match are listed, with the number of matching files, and subfolders are included. If nothing matches in the open folder, the page says how many files match elsewhere, or what each filter finds on its own.

**Default filters** (Settings → Pages) apply whenever the page is opened, for example "Not optimized" and "Last 24 hours". **Reset to default** in the panel returns to them.

### Selecting and queueing

Tick files or whole folders, then click **Queue for encoding** in the bar at the bottom, optionally with another **preset**. To tick several rows at once, click the first and Shift+click the last, or press on a box and drag over the rows. This works in every list with boxes, also on the Status page.

![Review: what is ticked, by folder](images/web-ui-files-review.png)

- **Ticks stay** while you open other folders, filter, search or load more, and when you reload the tab. The × in the bar clears them.
- **A ticked folder** stands for every file in it that passes the filters shown when you click the button, at any depth. To leave out a single file, untick the folder and tick the others.
- **Optimized files** in a ticked folder are left out when queueing. A file you tick yourself is always queued. Files already in the queue are never queued twice.
- **Review** lists everything ticked, by folder, says what is left out and why, and removes single entries. **Also encode the N already optimized** there queues those files, too.
- **Replace selected…** replaces the originals of all ticked files that have a finished encode, see [Replacing several files](Replacing-Originals#replacing-several-files). With the [language tag](Replacing-Originals#language-tag) turned on, **Fix language tags…** is there, too.

### Files in the list

- **Sorting:** click a column header, or use the **by name** menu above the list. Clicking again reverses the order, a third time turns it off. Folders follow the sorting by name, size, date added and status (share of optimized files). Files without a value come last.
- **Columns:** **Columns** hides and shows them. By itself the page shows as many as there is room for: Duration, for example, appears in a wide window or with the folder list hidden. After your own choice, **Choose by width** goes back to that. Drag the edge of a column header to change its width; a double-click or **Reset widths** goes back to automatic widths. Your browser remembers both.
- **Status:** the file being encoded shows **Encoding**, and an offered file whose last encode failed has a red **Failed** marker until it is encoded successfully.
- **Buttons:** a file with a finished encode has a **Replace…** button (two arrows) and a bin to [delete the encode](Replacing-Originals#not-happy-with-an-encode). A replace that waits for the worker has an × to cancel it. The round arrow [scans the file or folder again](Scanning#single-shares-files-and-folders).
- While replaces are ongoing, a [progress bar](Replacing-Originals#progress) shows at the top of the page.

### Files on a phone

- The folders open one after the other. The title is the open folder, the link above it leads back.
- Each file shows its name, then codec, resolution, bitrate, size and status. Some words are shorter: "HEVC", "AVC", "To review", "Filtered". A file with an encode also shows its bitrate after the arrow.
- **Tap a file name** to see its duration and date added and the button to scan it again.
- **All** ticks the whole folder. The bar for ticked files appears above the tab bar.

<img src="images/web-ui-files-phone.png" width="300" alt="The Files page on a phone, with a season opened">

## Status

The running encode, four lists as tabs, and the scan.

![The Status page: the running encode and the Awaiting review tab](images/web-ui-status.png)

### The running encode

The block at the top shows the progress, time left, speed, preset and what the original is like. Without an encode it says why: the queue is empty or paused, or the worker waits for something.

**Encodes in several steps** have one bar per step: a 2-pass encode (average bitrate) shows **Pass 1 · Analysis** and **Pass 2 · Encoding**, a scan for foreign-audio subtitles is its own step. The big number and the time left are for the whole file. During the analysis the time left is marked *about*, because the encoding pass is assumed to take as long.

**Pause** holds the encode, and **Continue** goes on exactly where it stopped, without losing progress. The worker follows within a few seconds. While paused, the encode keeps its memory, the source file stays open and a Mac stays awake. Replaces go on. If the worker is stopped or restarted meanwhile (e.g. a restart of the Mac or `docker stop`), the file starts over from the beginning. Pausing needs a worker of version 4.11 or newer.

**Stop, continue with next** ends the encode and goes on with the queue. **Stop all** ends it and pauses the queue until **Resume**: the files left in the queue wait, and so does anything queued after them. If no files were left, or once you remove those that wait, there is no pause. Both delete the partly encoded file, and the file is offered again.

### The lists

- **Live updates:** progress, counts and lists update every few seconds and keep your place, your ticks and the rows you loaded. Buttons work without loading the page again. If the server can't be reached, **no connection** shows next to **Live updates**. The round arrow reloads the lists right away.
- **Search** finds words of the file name or folder. The line above a list says what is in it.
- **Sorting:** click a column header: ascending, descending, off. The order is remembered.
- **Ticking:** the box in the header ticks every entry shown. **Select all N matching** then also takes those that aren't loaded yet; a list shows 100 entries at a time.
- **Columns** hides columns, and dragging the edge of a header changes a width (or ←/→ while the edge has the focus). Each tab has its own, remembered by your browser.
- With little room, the result filter, sorting and the buttons for the whole list are in the **⋯** menu, together with **About this list**, which explains the tab. The buttons for ticked entries are then a bar at the bottom.

### Queue

The running and the waiting entries in the order the worker encodes them, with preset, codec, resolution, bitrate and size.

- **Reorder** waiting entries: drag a row's handle, use its arrows, or **Move to top** / **Move to bottom** for ticked rows. This isn't possible while a column is sorted.
- **Remove** entries with their ×, **Remove selected** or **Remove all waiting…**. On tablets a row's ⋯ menu holds the arrows and the ×. To see removed entries, choose **Removed (N)** in the list filter.
- A divider marks where the **next run** starts. Moving an entry of the current run puts it and everything after it into a new run, which starts when the current one is finished. The presets chosen when queueing are kept.

### Awaiting review

Finished encodes that wait for **Replace…**, also from earlier runs. **Size** is the encode's, **Saved** is what replacing the original frees ("larger" if the encode is bigger). **Bitrate** shows the original's and, after the arrow, the encode's, estimated from its size. **Preset** is the one the encode was made with, which helps to pick another one for a new try. The line above the list adds it all up.

- **Replace…** (two arrows) for one entry, **Replace selected…** or **Replace all finished…**; see [Replacing originals](Replacing-Originals). A replace that waits for the worker shows "Replacing…" with an × to [cancel it](Replacing-Originals#cancelling-a-replace).
- An encode you don't like can be deleted with the bin or **Delete selected…**; see [Not happy with an encode?](Replacing-Originals#not-happy-with-an-encode)
- **Dismiss selected** and **Dismiss all shown** only hide entries here. The encodes stay, with their **Replace…** button on the Files page.

### History

Every encode result (done, failed, stopped, missing, already exists) and every finished replace, newest first. The filter shows only one kind of result. For a replace, codec, resolution and bitrate are those of the new file.

- With Plex connected, each replace says **Plex updated**, **Plex checking** or **Plex not updated** (see [Plex](Replacing-Originals#plex)).
- **Queue again** queues a failed or stopped file with the preset it had, per row or for the ticked ones. A finished encode that still waits has a **Replace…** button.
- **Dismiss selected**, **Dismiss all shown** and **Dismiss** for entries older than 1, 7 or 30 days only hide entries. A new result of the same file shows again, and a failed file keeps its Failed marker on the Files page.
- Entries older than `HISTORY_KEEP_DAYS` (30 by default) are hidden automatically.
- **Delete history data…** forgets all results, dismissals and replace results and deletes finished batch files and logs of failed encodes. Encoded files are not touched.

### Kept originals

The originals that **Replace…** kept in `.replaced/`, with size, date and the space saved. Delete ticked ones with **Delete selected…**, or all that were kept longer than a number of days, permanently. The **Replacement** column warns when the new file is no longer in the library, can't be checked (share not reachable) or wasn't picked up by Plex.

Originals whose replacement is missing or can't be checked are never deleted unless you tick them and **Also when the replacement is missing**. With `KEEP_ORIGINALS_DAYS`, originals are deleted automatically, except those and the ones Plex hasn't confirmed.

### Scan

The last scan, the [progress of a running one](Scanning#progress) and when the next [automatic scan](Scanning#automatic-rescan) is due.

### Status on a phone

- The running encode shows its progress, time left, file and bar. The arrow in its corner opens the details and the buttons. The ring around the **Status** icon shows the progress on every page.
- The tabs are named shorter (**Review**, **Kept**) so all four fit, and entries show as cards. **All** ticks every entry shown.
- The buttons for ticked entries appear in a bar at the bottom, everything else is in the **⋯** menu.

## Stats

At the top, a **fun fact** about your library, a different one on every visit: how long it would take to watch everything, how high a stack of DVDs it would fill, your biggest show, the busiest day of your encoder and more. Runtimes over 6 hours and bitrates over 150 Mbit/s are treated as errors in the file's data and left out.

Below it, key figures (optimized share, size not optimized yet, median bitrates, free space) and charts by codec, bitrate, file size, resolution, library folder and status. Every bar has its number, hovering it shows the parts, and **Show as table** lists the values.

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
| Review & replace | **Replace** | The name **Replace…** suggests (codec tags, your release group, the quality), with an example that follows what you type; the [language tag](Replacing-Originals#language-tag), and whether originals are kept and when kept ones are deleted ([Replacing originals](Replacing-Originals)). |
| Integrations | **Plex**, **Obsidian** | The Plex connection with **Test connection** ([Connecting Plex](Replacing-Originals#connecting-plex)); the notes folder. |
| Interface | **Appearance**, **Notifications**, **Pages** | Theme, mode (light or dark), accent color, text size, density, contrast, animations and the date format; [notifications](#notifications); the Files page's default and date filters and how long the Status page's History shows entries. |
| System | **Login & security**, **API**, **About** | The account, two-factor and [single sign-on](#single-sign-on-oidc); [tokens](API) for other programs; version, how this install runs, HandBrakeCLI (here and on the worker), ffprobe, the data folder, settings file and database. |

Each key is described in [Configuration](Configuration). The ⓘ next to a setting explains it and names its `config.env` key and default. A dot marks a setting that differs from its default, and **Reset to default** sets it back. Folder fields show for each path whether it exists while you type. Values may use `$HOME`, but no other `$`, quotes or backslashes, because `config.env` is read by the shell.

As soon as something changed, a bar at the bottom says how many changes aren't saved, with **Save** and **Discard**. Leaving the page with changes asks first. On a phone, **Settings** opens a list of all pages, with your account and the theme button below it.

Under **Appearance**, a change shows right away while you choose, and **Discard** brings the saved look back. The **Mode** there (System, Light or Dark) applies to every browser. The theme button in the sidebar changes it for one browser only; the Appearance page then shows a note with **Follow this setting** to undo that. **Animations** set to **Reduced** turns off all movement; **System** follows the device's own setting for less motion.

**Themes:** besides **Modern** (the standard look, light or dark, in your accent color) there are two retro themes, each shown as a small preview in the picker:

- **Retro**, inspired by Windows ME: grey 3D buttons and frames, navy title bars, classic scroll bars with arrow buttons and progress bars made of blocks.
- **Millennium**, inspired by Windows XP: a blue sidebar and title bars, soft rounded buttons with an orange glow, green progress bars made of blocks and blue scroll bars.

Both are light only and use their own colors, so **Mode**, **Accent color** and the theme button are hidden while one of them is shown. Tick **Use the chosen theme in this browser only** to keep a theme for the browser you're using, e.g. Modern on the phone and Retro on the desktop. The picker then changes only this browser, at once and without saving; untick it to follow the setting again. Firefox draws the scroll bars only in the theme's colors, without the arrow buttons. The themes use Tahoma (and Trebuchet MS for titles) where it's installed, otherwise a similar system font.

![The Retro theme](images/web-ui-theme-retro.png)

![The Millennium theme](images/web-ui-theme-millennium.png)

Under **Pages**, **Files page**:
- **Default filters:** the codecs, statuses and date filter the Files page starts with. Nothing ticked shows all files. They apply to everyone using the web UI.
- **Date added filters:** the choices under "Added" on the Files page. Each has a label and a range: newer than an amount and/or older than another, in hours, days, weeks, months or years (months and years by the calendar). Examples: newer than 2 weeks ("Last 2 weeks"), newer than 3 months and older than 1 month ("1 to 3 months ago"), older than 1 year. An empty label is filled in from the range. The arrows change the order, the bin deletes a filter, **Add a filter** adds one. A default that uses a filter follows it when its range is changed. **Custom range…** with two dates is always offered on the Files page as well.

## On a phone

On phones the pages are in a tab bar at the bottom. The page's name is at the top, and on a page inside another one (a folder, a preset, a settings page) a link above it leads back. Panels such as **Replace…** open from the bottom.

- The **Status** tab shows how many files await review, and a ring around its icon the progress of the running encode. A ring around **Files** shows the [scan's progress](Scanning#progress).
- Buttons and boxes react to a tap within at least 44 × 44 px, also on tablets. A tap anywhere in a row's box cell ticks it.
- Lists are laid out for the small screen, see [Files on a phone](#files-on-a-phone) and [Status on a phone](#status-on-a-phone).

### Install it as an app

On a phone, tablet or computer, Handlebreaks can be added to the home screen (or the dock) and then opens like an app: full screen without the browser's address bar, with its own icon, starting on the Status page.

- **iPhone and iPad (Safari):** Share → **Add to Home Screen**.
- **Android (Chrome):** menu → **Add to Home screen** (or **Install app**).
- **Chrome or Edge on a computer:** the install icon at the end of the address bar.

On Android, long-pressing the icon offers shortcuts to Status, Awaiting review and Files (right-click on a computer). The app follows the theme you choose, also in the status bar. Pull down at the top of a page to refresh it: Status and Files refresh in place and keep what is ticked.

The home-screen icon is the amber logo on a dark tile in both light and dark mode: iOS can't take a separate dark icon from a web app and darkens it itself, which a dark tile survives. If you added Handlebreaks to your home screen before version 3.23, remove it and add it again to get the new icon.

When the address is `https` (or `localhost` on the computer itself), the app also keeps its styles and scripts, and shows a page of its own when the server can't be reached, e.g. the Mac is asleep or you are outside your network: **Handlebreaks isn't reachable**. It checks every few seconds and opens the page as soon as the server answers again. Over plain `http://<IP>:7979` browsers don't allow this part: the app still installs on iPhone and iPad, Android adds it as a shortcut, and an unreachable server shows the browser's error page. For `https` put a reverse proxy in front (see [Security](Security)). Pages and data are never kept on the device; the app always shows the server's current state.

### Tab bar while scrolling

On a phone, the tab bar at the bottom slides away while you scroll down, so together with the browser's hiding address bar almost the whole screen shows the list. Scrolling up a little, or reaching the top or the end of the page, brings it back. The bar for ticked files, notifications and the bar with **Save** move down with it.

## Notifications

Notifications pop up in the bottom right corner of any open page (above the tab bar on phones) when something happens in the background:

| Notification | When |
|---|---|
| Encode finished / failed | An encode of the worker finished or failed. Several at once are combined ("5 encodes finished"). |
| Run finished / interrupted | A worker run of two or more files finished (with a summary like "12 encoded, 1 failed"), or was interrupted because a share or the output folder went offline (with how many files went back into the queue). Also comes when the run ended while the web UI wasn't running. |
| Replaced / Replace failed | A replace job was done or failed. Several at once become one notification ("8 files replaced"). |
| Language tag fixed / Rename failed | A file was renamed by **Fix language tags…**, or that failed. Part of the "Replaces" kind. |
| Plex not updated | Plex didn't pick up a replaced file (see [Replacing originals → Plex](Replacing-Originals#plex)). Part of the "Replaces" kind in Settings → Notifications. |
| Scan finished / New files found / Scan failed | A manual scan finished, any scan found new files to encode (the link opens the Files page filtered to the last 24 hours, even if that isn't one of your date filters), or a scan failed. Automatic scans that found nothing new stay quiet. |
| Not reachable / Reachable again | A share or the output folder went offline or came back. |
| API token expires soon / Changed through the API | A token expires within 7 days, or a program changed something with one ([API](API)). |
| Old originals deleted | Kept originals were deleted automatically (`KEEP_ORIGINALS_DAYS`). |

- Each notification links to where it happened (the arrow icon) and can be closed right away (×).
- Otherwise it hides after `NOTIFY_SECONDS` (8 by default), with a bar at its bottom running down until then. The time stands still while you hover over the notifications or a panel covers them. Errors stay until you close them (`NOTIFY_ERRORS_STAY`).
- Up to four show at once (three on phones). More wait behind **+N more** below them and move up as others go; their time only starts once they show. The button shows all of them, and then turns into **Show fewer**.
- **Clear all notifications** at the bottom closes all of them at once, waiting ones too.
- **Handlebreaks was updated** shows in pages that were open during an update. **Reload the page** gets the new version; × hides the note until the next update.
- Notifications on screen stay when you switch pages or reload (in the same tab), with the time they had left.
- Pages opened later show what happened in the last 24 hours since a page of the web UI was last open in that browser. With several tabs open, each notification appears in only one of them.
- Your own actions (queueing, removing, deleting) aren't notified, since the page confirms them right away.
- **Settings → Notifications** chooses which kinds to show (`NOTIFY_EVENTS`).
