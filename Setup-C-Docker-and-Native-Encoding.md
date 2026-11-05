The container runs the web UI and the scans, and the Mac keeps encoding natively with launchd. Use this to get the web UI without installing Python packages on the Mac while keeping native encoding speed.

1. Do [Setup A](Setup-A-Native-macOS) steps 1 to 4 and step 7, but install only the encoding worker (`local.plex-encoding.plist`), not the web UI agent.
2. Make sure each folder setting in `config.env` contains the Mac path and the container path, e.g. `SHARE_1="/Volumes/Media/Movies:/media/Movies"`. The template already does this.
3. Do [Setup B](Setup-B-Docker) step 1 in the native install folder (it already has `docker-compose.yml` and `.env.example`, so only `cp .env.example .env`) and also set `HOST_APP_DIR` in `.env` to the native install folder (e.g. `/Users/you/scripts/encoding`).
4. Start with both compose files:
   ```bash
   docker compose -f docker-compose.yml -f docker-compose.hybrid.yml up -d
   ```
5. Open <http://127.0.0.1:7979> and create the account with the setup code from `docker compose -f docker-compose.yml -f docker-compose.hybrid.yml logs encoding | grep "setup code"` (it is also in `.setup-code` in the native install folder), see [Signing in](Web-UI#signing-in).

The container and the Mac then share `config.env`, `queue/` and `logs/`. Batches queued in the container are picked up by launchd on the Mac, and the Status page shows the Mac's progress. The container never encodes in this mode (`docker-compose.hybrid.yml` sets `WORKER_ENABLED=0`).

The database is in a separate Docker volume, because SQLite must not be used from the Mac and the container at the same time through a shared folder. Run `encoding.py` only inside the container in this setup:

```bash
docker compose -f docker-compose.yml -f docker-compose.hybrid.yml exec encoding python3 encoding.py queue 1,2
```

The preset editor in the container uses what the Mac's HandBrakeCLI supports (the worker publishes it when it starts), not the container's older HandBrakeCLI. See [Presets](Presets).

With Plex connected, list both addresses in `PLEX_URL`, see [Connecting Plex](Replacing-Originals#connecting-plex).
