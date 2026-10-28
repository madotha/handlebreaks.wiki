```bash
launchctl bootout gui/$(id -u)/local.plex-encoding
launchctl bootout gui/$(id -u)/local.plex-encoding-web
rm ~/Library/LaunchAgents/local.plex-encoding*.plist
docker compose down -v          # Docker: also deletes the data volume
```

Then delete the program folder. Your library is never modified except by replaces you started, and encoded files stay in the output folder, as do kept originals in `<output folder>/.replaced/`.
