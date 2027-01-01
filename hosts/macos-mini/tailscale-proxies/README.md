# Tailscale front doors for Plex and Jellyfin (macos-mini)

Backup path in case `plex.kanokgan.com` / `jellyfin.kanokgan.com` (Cloudflare tunnel `macos-mini`) stop being usable, for example under the free plan's limits on proxied video. Tailnet only, no Cloudflare involved.

| URL | Container | Proxies to (host) |
|---|---|---|
| `https://macos-mini-plex.dove-komodo.ts.net` | `macos-mini-plex` | Plex, `localhost:32400` |
| `https://macos-mini-jellyfin.dove-komodo.ts.net` | `macos-mini-jellyfin` | Jellyfin, `localhost:8096` |

Why containers: `tailscale serve` on the host can only publish under the device's own name (`macos-mini`), and Tailscale Services did not work here. A container per app gives each its own tailnet device and name, the same pattern as the Tailscale sidecars in the clusters. The apps stay native (ADR 0008); the containers only forward traffic.

## Prerequisites
- A container runtime on the mini that provides `docker compose` and `host.docker.internal` (OrbStack, Colima or Docker Desktop). It must start at login, like everything else here (FileVault is on).
- HTTPS certificates enabled for the tailnet (admin console > DNS > HTTPS Certificates).
- Plex only: add `https://macos-mini-plex.dove-komodo.ts.net` under Settings > Network > Custom server access URLs, or clients will not use it.

## Set up
```sh
cd hosts/macos-mini/tailscale-proxies
cp env.template .env        # fill in TS_VERSION and TS_AUTHKEY (the file is gitignored)
docker compose up -d
```

## Verify
```sh
docker compose ps                                   # both Up
docker logs macos-mini-plex 2>&1 | tail -5          # "Switching ipn state Running"
curl -sI https://macos-mini-jellyfin.dove-komodo.ts.net | head -3   # from a tailnet device: 302
curl -sI https://macos-mini-plex.dove-komodo.ts.net | head -3        # 401 (Plex, unauthenticated)
```
The two devices also appear in the Tailscale admin console.

## Operate
- Upgrade: change `TS_VERSION` in `.env`, `docker compose pull && docker compose up -d`. State is in the named volumes, so the devices keep their names.
- Remove: `docker compose down -v`, then delete the two devices in the admin console.
- If a device shows up as `macos-mini-plex-1`, an old device with that name still exists: delete it in the admin console and recreate the container.
- The auth key is only needed for the first start. Revoke it in the admin console once both devices are up, or let it expire.

## Not done / to confirm
- The runtime choice and its autostart after a reboot are not recorded yet.
- `host.docker.internal` reaching the native apps is assumed, not yet tested on this Mac.
