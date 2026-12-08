# 0013. Plex moves to the Lenovo's cluster `extreme`

- Status: proposed
- Date: 2026-12-08

## Context
Since [ADR 0008](0008-native-media-servers-on-mini.md), Plex and Jellyfin run as native macOS apps on the Mac mini, outside Flux, for hardware transcoding with VideoToolbox. That exception has costs that have grown since:
- Plex is not in Git and cannot be rebuilt from the repo. Its settings and library database (the household's watch history) have no designed backup.
- The mini (M2, 8 GiB of RAM) is meant to become the warm standby for Immich ([ADR 0004](0004-mini-as-immich-standby.md)); a media server competes with that for memory.

Meanwhile the Lenovo has become the production machine. It has an NVIDIA GeForce GTX 1650 (4 GB of VRAM, NVENC), already shared between pods by time-slicing into 4 slices (Immich uses 2), and it already mounts the NAS shares over CIFS. The owner has a lifetime Plex Pass, so hardware transcoding and remote streaming are licensed on any server.

## Decision
- **Plex runs on `extreme` under Flux**, in namespace `plex`, with one GPU slice (`nvidia.com/gpu: 1`, `runtimeClassName: nvidia`). Its manifests follow the other apps (`apps/base/plex/`, `apps/extreme/plex/`). The image, the networking (host network or a NodePort) and the NodePort number are chosen when the manifests are written and recorded in [plex.md](../services/plex.md).
- **Config and database on the host at `/srv/plex`** (a static PV, outside k3s's state, like `/srv/immich`). Media from the NAS is mounted read-only. The transcode directory is an `emptyDir`.
- **The library database is moved, not recreated.** The mac's data folder is copied to the Lenovo, following Plex's guide for moving an install to another system. A move from macOS to Linux is not officially supported, so the plan expects to redo the settings and to claim the server again. Four layers protect the watch history: a cold backup of the mac's data before anything else, plex.tv's "Sync My Watch State and Ratings" on every account, a careful path migration, and a nightly copy of `/srv/plex` to the NAS. Details and the runbook are in [plex.md](../services/plex.md).
- **Precondition:** the Lenovo's second 2 TB NVMe is installed before the cutover (the root volume was at about 82% on 2026-10-21, and Plex metadata lands on `/srv`).
- **Fallback:** the mini's Plex stays installed and stopped, with its data, until the new server is verified, has soaked about two weeks, and a restore from the NAS copy has been tested.
- **Jellyfin is out of scope** and stays native on the mini. What to do with it is an open item, not part of this decision.

## Alternatives considered
- **Stay native on the mini:** keeps the better media engine (VideoToolbox), but Plex stays outside Git with no designed backup, and it keeps memory on the machine meant for the Immich standby.
- **Move Plex and Jellyfin together now:** twice the migration risk at once, and Jellyfin's future is not decided. One service at a time.
- **Drop Plex for Jellyfin:** rejected. The owner has a lifetime Plex Pass, and the household uses Plex.
- **Plex in the mini's Lima VM:** in Git, but no hardware transcoding in the VM (the reason for ADR 0008), on a VM sized for Immich.

## Consequences
- Plex becomes rebuildable from the repo plus the NAS backup, which ends ADR 0008's exception for Plex.
- Transcode quality drops: the GTX 1650's NVENC is older than the M2's media engine, with lower quality per bitrate and no AV1 encoding. Its 4 GB of VRAM is shared with Immich's machine learning and transcoding, so concurrent streams plus ML can run out of VRAM. Test two hardware transcodes while ML runs before the cutover.
- The Lenovo becomes a bigger single point of failure: if it is down, photos, budget, notes and media are all down.
- The server gets a new identity: it must be claimed again, and library sharing with other accounts may have to be granted again. Its settings (from the mac plist) are re-entered by hand.
- In-progress playback positions can be lost if the database copy fails, because plex.tv syncs completed watches only.
- A third root-owned or service-owned tree on `/srv` with its own nightly NAS job (no alert on a failed night until monitoring stage 3).
- Revisit when Jellyfin's future is decided, and if the mini's Plex is needed as a fallback after the soak.
