# macos-mini: Mac mini host-level setup

Things that run directly on macOS, outside the Lima VM and outside Flux (ADR 0008). Keep this current: if it is not here, a rebuilt mini will not have it.

## Installed
| What | How installed | Notes |
|---|---|---|
| Plex Media Server | app: `/Applications/Plex Media Server.app` | exposed as `plex.kanokgan.com` via the `macos-mini` tunnel, service URL `http://localhost:32400`. Data: `~/Library/Application Support/Plex Media Server` and the settings plist `~/Library/Preferences/com.plexapp.plexmediaserver.plist` (holds the Plex account token, never paste it). **Moving to the Lenovo** ([ADR 0013](../../docs/decisions/0013-plex-on-extreme.md), [plex.md](../../docs/services/plex.md)): after the cutover this copy stays installed, quit and with its data kept, as the fallback until it is retired. Do not start it while the Lenovo's Plex serves |
| Jellyfin | app: `/Applications/Jellyfin.app` | exposed as `jellyfin.kanokgan.com` via the `macos-mini` tunnel, service URL `http://localhost:8096` (the Lenovo's old `home-brain` tunnel, which had a `jellyfin` route, was deleted on 2026-10-21) |
| cloudflared | Homebrew `cloudflared` (version 2026.10.5 on 2026-10-28; autoupdate off, bump by hand: [docs/runbooks/upgrading-cloudflared.md](../../docs/runbooks/upgrading-cloudflared.md)) | system LaunchDaemon `/Library/LaunchDaemons/com.cloudflare.cloudflared.plist`, runs `tunnel run --token-file ...`; tunnel `macos-mini`; token file is outside the repo and never committed |
| Public hostnames (tunnel `macos-mini`) | Cloudflare dashboard | `plex.kanokgan.com` and `jellyfin.kanokgan.com` only (rows above). `immich.kanokgan.com` and `actual.kanokgan.com` are on the Lenovo's tunnel `ubuntu-extreme`; the mini's copies of them are reachable on the tailnet only. The Lima port forwards for the NodePorts (see `lima/zion.yaml`) stay in place for a future failover. Each hostname needs two dashboard items: the route (Zero Trust, Tunnels, `macos-mini`, Public hostnames) and a proxied DNS record of type Tunnel/CNAME to the tunnel in the `kanokgan.com` zone. `jellyfin` had only the route and did not resolve (`Could not resolve host`) until the record was added on 2026-12-20; compare with the `plex` row when checking |
| Tailscale front doors for Plex and Jellyfin | containers, [tailscale-proxies/](tailscale-proxies/README.md) | `macos-mini-plex.dove-komodo.ts.net` and `macos-mini-jellyfin.dove-komodo.ts.net`, tailnet-only backup path for the Cloudflare hostnames. One Tailscale container per app forwarding to `host.docker.internal`. Planned 2026-12-20, not yet deployed |
| Tailscale | macOS app | device `macos-mini`; `tailscale serve` publishes the k3s API on tailnet port 6443 (Lens) |
| Lima | Homebrew `lima` | VM `zion` (see `hosts/macos-mini/lima/zion.yaml`). The cluster is called `mini` (kubectl context, `clusters/mini/`, since 2026-10-20), but the VM and the k3s node keep the name `zion`: local-path volumes are tied to the node name, so renaming the node would orphan them |

## After a reboot
FileVault is on, so nothing user-level starts until someone logs in. The Lima VM `zion` (k3s with the old Immich and Actual copies) does not start by itself: on 2026-10-18, after a reboot and login, `limactl list` showed it `Stopped` and every service on the cluster was down, even though the external drive was mounted.

1. Log in and make sure `/Volumes/HighSpeed2T` is mounted (`ls /Volumes/HighSpeed2T/Immich/Backup`). Lima refuses to start without it (see `mounts` in `lima/zion.yaml`).
2. `limactl start zion`
3. Verify: `limactl list` shows `Running`, `kubectl --context mini get nodes` shows `Ready`, `curl -sI http://localhost:30283` answers.

Autostart is not set up yet. Candidate: `limactl start-at-login zion` (a launchd agent that runs after login, which fits FileVault). Untested: confirm it exists in the installed Lima version, that the VM comes up after a reboot, and what happens if the drive mounts late (the agent may not retry). Record the result here.

## To find out and record
- Whether Plex and Jellyfin are meant to be running now, and how they start (login item, launchd, manual). Both were not listening on 2026-10-12.
- Jellyfin: where it keeps its config/database. Both: where the media is mounted (NAS over SMB, which path); for Plex this is needed for the move (each library's folder paths, [plex.md](../../docs/services/plex.md) runbook step 2).
- How they are backed up and how a restore works. Plex: a one-off cold backup before the move (plex.md, layer 1); Jellyfin: nothing yet.
- Whether the apps start by themselves after a login (FileVault is on, so nothing here starts until the disk is unlocked).

## Not in Git by design
Secrets (tunnel token, Tailscale auth) stay out of the repo.
