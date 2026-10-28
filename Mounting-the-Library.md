The library must be reachable as a folder on the machine that scans and encodes.

## Finder (SMB)

Connect to the share in Finder (Go → Connect to Server, e.g. `smb://nas/Media`). It then appears under `/Volumes`, e.g. `/Volumes/Media` with folders like `Movies` and `Shows` inside. NFS shares mounted elsewhere (e.g. under your home folder) work the same way. To reconnect it after a restart, add the share to System Settings → General → Login Items.

## autofs (NFS)

Login items connect the share only after you log in, so the worker and Docker may start before it's there. For NFS, macOS's automounter (autofs) is more reliable: it mounts the share as soon as anything accesses its path, also right after a restart. For example, for the NFS export `nas:/volume1/Media` at `/Users/you/nfs/Media`:

```bash
# 1. Add a direct map to /etc/auto_master (once)
echo '/-  auto_nfs  -nosuid' | sudo tee -a /etc/auto_master
# 2. The mount itself (paths in the user folder need the /System/Volumes/Data prefix)
echo '/System/Volumes/Data/Users/you/nfs/Media  -fstype=nfs,resvport,rw  nas:/volume1/Media' | sudo tee /etc/auto_nfs
sudo chmod 644 /etc/auto_nfs
# 3. Unmount a share you mounted by hand, then reload the automounter
sudo automount -cv
```

macOS updates may reset `/etc/auto_master`; check it after an update if the share doesn't come back.

## Docker

Docker Desktop must be allowed to read the library and the output folder. `/Users` and `/Volumes` are shared by default; check under Settings → Resources → File sharing. If a share is mounted on the Mac after the container started, the container may keep seeing the empty folder; restart the container then (see [Restarts and offline shares](Restarts-and-Offline-Shares)).
