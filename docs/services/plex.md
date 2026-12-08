# Plex

Media server for the household: films and series from the NAS, streamed at home and remotely. The family uses it daily, and its library database holds everyone's watch history, which is the one thing here that cannot be recreated from the media files.

**Status (2026-12-08): moving from the Mac mini to the Lenovo** ([ADR 0013](../decisions/0013-plex-on-extreme.md), proposed). Today Plex still runs as a native macOS app on the mini ([ADR 0008](../decisions/0008-native-media-servers-on-mini.md)). Nothing is deployed on `extreme` yet. Phases: docs (this file), manifests on a test endpoint, the nightly backup job, then the cutover the owner runs. **Paused after the docs (2026-12-08) until the Lenovo's second 2 TB NVMe is installed**; phase 2 resumes from the questions under "Open items". Jellyfin is out of scope and stays on the mini.

## What runs where

| | Mac mini (today) | Lenovo (`extreme`, planned) |
|---|---|---|
| Server | `Plex Media Server.app`, native, hardware transcoding with VideoToolbox | container in namespace `plex`, image pinned to the mac's Plex version for the move (chosen in phase 2), one GPU slice (`nvidia.com/gpu: 1`, `runtimeClassName: nvidia`, NVENC) |
| Data | `~/Library/Application Support/Plex Media Server` (database, metadata, settings except the ones below) and `~/Library/Preferences/com.plexapp.plexmediaserver.plist` (server settings and identity, **contains the Plex account token**) | `/srv/plex` on the host (static PV, mounted at `/config`; the data folder is `/srv/plex/Library/Application Support/Plex Media Server` with the usual images, confirmed in phase 2). Settings live in `Preferences.xml` inside the data folder |
| Transcode | the app's default | `emptyDir` (on the node's disk, under k3s's state; disposable) |
| Media | NAS shares over SMB, mounted on macOS (paths to record) | the host's CIFS mounts of the NAS media shares, mounted **read-only** into the pod (paths kept off Git, pattern in [fstab.example](../../hosts/ubuntu-extreme/fstab.example)) |
| Public | `plex.kanokgan.com` via tunnel `macos-mini`, service `http://localhost:32400` | `plex.kanokgan.com` via tunnel `ubuntu-extreme`, after the cutover (port chosen in phase 2) |
| Tailnet (test, debug) | none | sidecar `ubuntu-extreme-plex`: `https://ubuntu-extreme-plex.dove-komodo.ts.net` |
| Backup | none designed (layer 1 below is a one-off) | Plex's own database backup every three days, plus a nightly host job `/srv/plex` -> NAS (phase 3) |

### Hostnames

| Name | What | Where |
|---|---|---|
| `plex.kanokgan.com` | production, public through Cloudflare | the mini until the cutover, then the Lenovo |
| `ubuntu-extreme-plex.dove-komodo.ts.net` | test and debug, tailnet only | the Lenovo's instance |

Plex clients usually find the server through plex.tv rather than by hostname; `plex.kanokgan.com` is entered in the server's "Custom server access URLs" setting, which does not carry over (see the runbook).

### GPU and VRAM

The GTX 1650 is time-sliced into 4 `nvidia.com/gpu` slices ([configmap](../../infrastructure/base/nvidia-device-plugin/configmap.yaml)); Immich's server and machine learning take one each, Plex takes a third. Slices share the 4 GB of VRAM with no isolation: concurrent transcodes plus Immich ML can run out of memory. Its NVENC is older than the M2's media engine: lower quality at the same bitrate, no AV1 encoding.

## Protecting the library database (four layers)

1. **Cold backup on the mac, before anything else** (owner). With Plex quit: the data folder without `Cache/` as a tar, plus an export of the plist, stored on the NAS in a dated folder `ZionLabs/Plex/Backup/mac-cold-<YYYY-MM-DD>/` (so it never mixes with the Lenovo's nightly copy in the same parent folder). Commands in the runbook, step 1.
2. **plex.tv "Sync My Watch State and Ratings"**, turned on by the owner and by each other account in their own settings (a shared user must enable it themselves), running for several days before the cutover. Limits: completed watches only, not in-progress positions; only libraries using the Plex Movie and Plex TV Series agents.
3. **A careful migration**: the data folder is copied, the media paths are kept or re-mapped without letting Plex empty its trash, and old paths are removed only after playback works. The runbook below.
4. **On the Lenovo**: Plex's scheduled task "Backup database every three days" on, plus a nightly host job that copies `/srv/plex` to `/ZionLabs/Plex/Backup` on the NAS (excluding `Cache/` and the transcode directory). Its restore is tested before the mini's Plex is retired.

If the copy fails, the fallback is a fresh server on the Lenovo: layer 2 restores completed watches, in-progress positions are lost.

## Runbook: move Plex from the mac to `extreme`

The owner runs every step. Data-loss risk sits in steps 1, 6 and 8; stop if a check fails. Rollback until step 9: stop the Lenovo's Plex, start the mac's, and the hostname has not moved yet. After step 9: move the hostname back; anything watched on the Lenovo since is lost on the mac unless plex.tv synced it.

### Gates (all true before the cutover)
- The Lenovo's second NVMe is installed and the volume extended ([storage plan](../../hosts/ubuntu-extreme/README.md)).
- Layer 1 done, and its tar lists cleanly.
- Layer 2 on for every account for several days.
- The test instance (phase 2) verified on the tailnet, including a rehearsal with the cold backup (step 3) and **two hardware transcodes at once while Immich ML runs**, watching `nvidia-smi` on the Lenovo (both `Plex Transcoder` processes listed, no out-of-memory in the pod logs).
- The nightly backup job (phase 3) installed, run once by hand, timer not yet enabled.

### 1. Cold backup on the mac (layer 1)
```sh
# On the mac. Quit Plex first (menu bar icon, Quit), then check nothing is left running:
pgrep -l "Plex Media Server"          # must print nothing
cd ~/Library/Application\ Support
# Database integrity before anything else ("ok" expected):
"/Applications/Plex Media Server.app/Contents/MacOS/Plex SQLite" \
  "Plex Media Server/Plug-in Support/Databases/com.plexapp.plugins.library.db" "PRAGMA integrity_check;"
D=mac-cold-$(date +%F); mkdir -p ~/plex-backup/$D
COPYFILE_DISABLE=1 tar --no-mac-metadata -czf ~/plex-backup/$D/plex-data.tar.gz --exclude "Plex Media Server/Cache" "Plex Media Server"
defaults export com.plexapp.plexmediaserver ~/plex-backup/$D/com.plexapp.plexmediaserver.plist
tar -tzf ~/plex-backup/$D/plex-data.tar.gz | tail -3     # lists without errors
du -sh ~/plex-backup/$D/*
# Copy the folder to the NAS: ZionLabs/Plex/Backup/$D/ (SMB mount from script/auto-mount.sh, or Finder). Then start Plex again.
```
`COPYFILE_DISABLE=1` and `--no-mac-metadata` keep macOS `._*` files out of the archive, which would otherwise appear as stray files on Linux. The plist holds the Plex account token: never paste its contents anywhere (to read a single setting, `defaults read com.plexapp.plexmediaserver <Key>`).

### 2. Write down the mac's settings
The plist does not carry over, so the Linux server starts with Plex defaults. Note from the mac's web UI (Settings): server name, Remote Access, Network ("Custom server access URLs", "LAN Networks", "Secure connections"), Transcoder (hardware acceleration, transcoder quality), Library (scan and trash settings), Scheduled Tasks, and which accounts the libraries are shared with. Also record **each library's folder paths** (Manage Library, Edit, Add folders): they decide step 7.

### 3. Rehearsal on the test instance (recommended)
Restore the cold backup into the test instance's `/srv/plex` (steps 5 to 8 with the tar from step 1), on the tailnet name only, and check that the libraries map and play. It tests layer 1's restore and the path mapping while the mac is still serving. Then stop the test instance and empty `/srv/plex` before the real copy. Do not share libraries from the test instance or move any hostname to it.

### 4. On the source, the day of the cutover
1. Mac: Settings, Library: turn **off** "Empty trash automatically after every scan" (so the source's own database never drops items, and the copy carries that state).
2. Final cold backup: repeat step 1 (Plex quit). Leave Plex quit from now on: the mac's copy is the fallback, frozen at this moment.
3. Copy the tar to the Lenovo (for example `scp ~/plex-backup/<D>/plex-data.tar.gz ubuntu-extreme:/tmp/`; it is big, check free space with `df -h /tmp` first).

### 5. Place the data on the Lenovo
The Plex pod is at 0 replicas (or not deployed) during this step.
```sh
# On the Lenovo:
sudo install -d -m 0750 "/srv/plex/Library/Application Support"
sudo tar -C "/srv/plex/Library/Application Support" -xzf /tmp/plex-data.tar.gz
# Remove the macOS-only parts (Plex downloads the Linux versions):
sudo rm -rf "/srv/plex/Library/Application Support/Plex Media Server/Codecs"
# Ownership: the UID/GID the container runs Plex as (decided in phase 2, recorded here):
sudo chown -R <plex-uid>:<plex-gid> /srv/plex
sudo find /srv/plex -name '._*' | head      # must print nothing
```

### 6. First start: settings before any scan
1. Commit `replicas: 1` in `apps/extreme/plex/`. Open the tailnet name and claim the server with a fresh claim token from `https://plex.tv/claim` (valid a few minutes, one use; never in Git or SOPS; how it is passed in is documented in phase 2).
2. **Before anything scans**, in Settings: Library, turn **off** "Empty trash automatically after every scan", "Scan my library automatically", "Run a partial scan when changes are detected"; Scheduled Tasks, turn **off** "Update all libraries during maintenance". Plex defaults may have these on, and a scan that cannot see the media would mark everything unavailable; with auto empty trash on, Plex would then delete those items with their watch history.
3. Re-enter the settings from step 2 (Transcoder: "Use hardware acceleration when available" and "Use hardware-accelerated video encoding" on; Network: LAN networks and custom access URL `https://plex.kanokgan.com:443`).

### 7. Media paths
Plex stores absolute paths (for example `/Volumes/<Share>/Movies`). Two ways:
- **Preferred: same paths.** Mount each media share in the container at the exact path the mac used (a Linux container can mount at `/Volumes/<Share>`). The copied database then matches without any re-mapping. Watch for case: macOS paths are case-insensitive, Linux paths are not, so the mount path must match the case stored in the database.
- **Fallback: add the new path next to the old one.** Per library, one at a time: Edit, Add folders, add the new path, keep the old one, scan that library. Plex matches the files at the new location to the existing items. Play a film or an episode from it. Only then remove the old path from that library.

### 8. Verify, then clean up
1. As the owner and as each other account: watch history, "Continue Watching" and "On Deck" look as on the mac; play from each library; one remote play through a hardware transcode (`nvidia-smi`).
2. Libraries shared again with the other accounts if the new identity dropped the shares (Settings, Manage Library Access).
3. Only after all libraries play from their final paths: turn "Empty trash automatically after every scan" back on, then Empty Trash, Clean Bundles, Optimize Database (Settings, Troubleshooting, or per library). Check the item counts did not drop unexpectedly.
4. Scheduled Tasks: "Backup database every three days" on; turn library updates back on as wanted.

### 9. Move the hostname
Cloudflare dashboard: remove `plex.kanokgan.com` from tunnel `macos-mini`, add it to `ubuntu-extreme` (service URL from phase 2). One hostname belongs to one tunnel. Test from a phone off Wi-Fi and off Tailscale.

### 10. Afterwards
1. Enable the nightly job: `sudo systemctl enable --now plex-nas-sync.timer` (phase 3). From now on only the Lenovo writes to `/ZionLabs/Plex/Backup` (except the dated `mac-cold-*` folders, written once).
2. Soak about 2 weeks with the mac's Plex quit and its data kept. Remove the old server from the plex.tv account only after retiring it.
3. Restore test from the NAS copy (runbook below), recorded under "Restore tests".
4. Retire the mac's Plex: record it in ADR 0008 and 0013, the tracker, `hosts/macos-mini/README.md` and the README; remove the tunnel route if still there.

## Backup

- Plex's own scheduled database backup (every three days, kept in `Plug-in Support/Databases/` in the data folder), copied off-machine by the nightly job.
- Nightly host job on the Lenovo, `rclone copy` (one way, never deletes) of `/srv/plex` to `/ZionLabs/Plex/Backup` on the NAS, excluding `Cache/` and the transcode directory; hourly NAS snapshots on `ZionLabs` cover a bad copy. Setup in [hosts/ubuntu-extreme/backup/](../../hosts/ubuntu-extreme/backup/README.md) (phase 3). No alert yet when a night fails (monitoring stage 3).
- Media is not backed up here: it is the NAS's own data.

## Runbook: restore from the NAS copy

1. Scale Plex to 0 (commit `replicas: 0`).
2. Move the current `/srv/plex` aside (`sudo mv /srv/plex /srv/plex.broken`), never delete it before the restore works.
3. Copy back: `sudo rclone --config /home/kanokgan/.config/rclone/rclone.conf copy zion-nas:/ZionLabs/Plex/Backup /srv/plex --exclude "mac-cold-*/**"`, then the ownership from runbook step 5.
4. If the live database is damaged, use the newest of Plex's own backups: in `Plug-in Support/Databases/`, replace `com.plexapp.plugins.library.db` with the newest `com.plexapp.plugins.library.db-<date>` (and delete the `-wal`/`-shm` files of the damaged one), Plex stopped.
5. Scale to 1, check watch history and play one item per library. Then delete `/srv/plex.broken`.

## Restore tests

None yet. Planned: the rehearsal of the mac's cold backup on the test instance (runbook step 3), and a restore from the nightly NAS copy before the mac's Plex is retired.

## Open items

- Phase 2: image choice, networking (host network or NodePort plus "LAN networks"), NodePort number, how the claim token is passed in, the container's UID/GID. Inputs needed first: the Plex version on the mac, the NAS media share names and the Lenovo's CIFS mount paths for them, the size of the mac's data folder, each library's folder paths on the mac.
- To decide before the rehearsal: try to keep the server's identity (copy the identity keys from the mac plist into `Preferences.xml`, untested) so library sharing survives, at the cost that the mac's Plex must never start again while the Lenovo serves.
- Phase 3: the nightly NAS job.
- Before the cutover: the gates above.
- Jellyfin: stays native on the mini; its future (move too, keep, or drop) is not decided.
- Check that Cloudflare's terms allow streaming video through the tunnel at the household's volume (true for the mini today as well).
- No monitoring of Plex itself yet (a probe on its identity endpoint, later).
