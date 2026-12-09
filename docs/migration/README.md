# Migration status

Rebuilding Zion Lab from the ad hoc setup into a Git-managed, reproducible one. Strategy ([ADR 0002](../decisions/0002-parallel-cluster-migration.md)): build new clusters only from this repo and migrate one service at a time. The legacy cluster `zion-old` (k3s on the Lenovo) was wiped on 2026-10-17 and the Lenovo rebuilt in place as `extreme` ([ADR 0009](../decisions/0009-rebuild-lenovo-in-place.md)). The Mac mini's cluster (called `zion` until 2026-10-20, now `mini`) carried production in between.

Never two instances writable against the same data. Clusters are named after the machine (`extreme`, `mini`), not the role.

Last updated: 2026-12-08

**Where things are:** the migration is done. Everything below runs on `extreme` from this repo, except Plex and Jellyfin (native on the mini, ADR 0008). Plex is moving to `extreme` ([ADR 0013](../decisions/0013-plex-on-extreme.md), proposed 2026-12-08); Jellyfin stays on the mini for now. The mini keeps old copies of Immich and Actual on purpose and is meant to become the Immich standby once a refresh procedure exists (ADR 0004). What is left is hardening, documentation and the open items at the bottom.

## Services

| Service | Runs on | Backup | Restore tested | Doc |
|---|---|---|---|---|
| Immich | `extreme` (cut over 2026-10-20 to 21); mini: old frozen copy, parked at 0 since 2026-11-21 | Nightly Lenovo to NAS `rclone` job (04:00, since 2026-10-21), plus Immich's own DB dump and hourly NAS snapshots | DB restore from a dump: 2026-10-11 (mini) and at the 2026-10-20 cutover (Lenovo). Library copied from the NAS to the Lenovo at the cutover. Not yet from the nightly job's output on the Lenovo | [immich.md](../services/immich.md) |
| Actual Budget | `extreme` (since 2026-10-17); mini: stale copy, parked at 0 since 2026-11-21 | Manual export to the NAS | Export and import onto the mini worked, 2026-10-12 | [actual.md](../services/actual.md) |
| SilverBullet | **Removed 2026-11-23** from both clusters (ran on `extreme` from 2026-10-25); manifests kept, not deployed | Backup job retired; last copy of the old space on the NAS | n/a | [silverbullet.md](../services/silverbullet.md) |
| Obsidian in the browser | `extreme` (`obsidian.kanokgan.com`, behind Cloudflare Access) | The vault is copied by Syncthing to the owner's other devices; no NAS job yet | Not done | [obsidian.md](../services/obsidian.md) |
| Syncthing | `extreme`, tailnet only; the Obsidian vault is joined and syncing | Config in `/srv/syncthing/config` is not backed up yet | Not done | [syncthing.md](../services/syncthing.md) |
| Oracle MCP (claude.ai reads TheOracle, read-only, not a migrated service) | `extreme`, live and tested on 2026-12-09 (public at `theoracle.kanokgan.com` behind Cloudflare Access, claude.ai connector connected), then parked at 0 replicas the same day: learning goal met (ADR 0012) | Nothing to back up: no state, the vault is read-only | n/a | [oracle-mcp.md](../services/oracle-mcp.md) |
| Monitoring | `extreme` (stages 1 and 2 live) | Prometheus data is disposable, Grafana is stateless (ADR 0010) | n/a | [monitoring.md](../services/monitoring.md) |
| GitHub mirror (backup of all GitHub repos, not a migrated service) | host timer on `ubuntu-extreme` (since 2026-11-13) | Bare mirrors with LFS, nightly to the NAS (05:00, ADR 0011) | Offline clone + `git lfs pull` from the NAS copy on the Mac, all 170 LFS objects present: 2026-11-13 | [github-mirror.md](../services/github-mirror.md) |
| Plex | native on the mini (ADR 0008); **moving to `extreme`** (ADR 0013, proposed): docs done; paused until the Lenovo's second NVMe is installed, then manifests, backup job and cutover | None designed yet; planned: cold backup of the mac's data before the move, then Plex's own DB backup plus a nightly Lenovo to NAS job | No | [plex.md](../services/plex.md) |
| Jellyfin | native on the mini (ADR 0008); stays there for now, future undecided | Unknown: how it starts, where config lives and how it is backed up are still to be recorded in [hosts/macos-mini/](../../hosts/macos-mini/README.md) | No | not in Kubernetes |

Not a migration, but worth knowing: SilverBullet was found unsuitable (it needs plugins for basics) and was removed on 2026-11-23, once Obsidian in the browser had proven itself.

Found on `zion-old` and decided when it was wiped on 2026-10-17:
- `monitoring` (kube-prometheus, Grafana, Alertmanager) and `web-scraper` (data 50Gi): dropped, their data discarded. Monitoring was rebuilt from Git (ADR 0010); the web scraper has not been.
- `cloudflare`: the in-cluster `cloudflared` and the tunnel `home-brain` are replaced by `cloudflared` on the host of each machine (tunnels `macos-mini` and `ubuntu-extreme`). `home-brain` was deleted in the dashboard on 2026-10-21. The Lenovo's Jellyfin was not migrated (ADR 0008).

## Foundation decisions

| Decision | Status | ADR |
|---|---|---|
| Migration strategy | accepted, partly superseded by 0009 | 0002 |
| Kubernetes on macOS | accepted: Lima VM + k3s | 0003 |
| Mac mini as Immich standby | accepted, not operational yet | 0004 |
| GitOps tool | accepted: Flux | 0005 |
| Repo layout | accepted | 0006 |
| Secrets | accepted: SOPS + age | 0007 |
| Plex and Jellyfin | accepted: native on the mini; partly superseded by 0013 (Plex) | 0008 |
| Rebuild the Lenovo in place, clusters named after machines | accepted | 0009 |
| Monitoring | accepted | 0010 |
| GitHub backup as portable bare mirrors | accepted | 0011 |
| claude.ai read-only access to the TheOracle vault (MCP) | accepted (amended 2026-12-08), live on 2026-12-09, parked at 0 replicas the same day | 0012 |
| Plex on `extreme` | proposed | 0013 |
| Ingress / DNS pattern (Tailscale + kanokgan.com) | undecided (the pattern works today) | - |
| NAS storage pattern | undecided | - |
| Backup approach | undecided | - |
| FileVault on the mini (unattended boot vs disk encryption) | undecided | - |
| Read-only cluster access for Lens and Claude Code | undecided | - |

## Done

- Bootstrap: repo and ADRs, guardrails (`.claude/`, pre-commit, secret scan), SOPS + age with end-to-end decryption through Flux (tested 2026-10-11, key in the password manager).
- `mini`: Lima VM and k3s, Flux with a read-only deploy key, k3s API on the tailnet for Lens (`macos-mini.dove-komodo.ts.net:6443`).
- `extreme`: rebuilt from this repo on 2026-10-17 (k3s, Flux, GPU device plugin, `cloudflared` on the host); Actual, then Immich (2026-10-20 to 21), SilverBullet (2026-10-25), then Obsidian and Syncthing; monitoring stage 1 (2026-10-17) and stage 2 (alert rules, Grafana on the tailnet, Telegram alerts).
- Rename of the mini's cluster `zion` to `mini` (2026-10-20, safe order in [ADR 0009](../decisions/0009-rebuild-lenovo-in-place.md)); the Lima VM and k3s node keep the name `zion`.
- Lenovo nightly NAS backup (2026-10-21, first `rclone check` clean over 556,496 files); NAS user `sc-zion` limited to `ZionLabs` and its home, old cronjob key removed (2026-10-21).
- Mini: Immich and Actual deliberately kept at 1 replica as old copies, Tailscale names only, no uploads, no backup job (decided 2026-10-21).
- External libraries mounted read-only into the Immich server on the Lenovo (2026-10-21); Postgres limits raised to 2 CPU and 3Gi.
- Immich upgraded to v3.3.4 on the Lenovo.
- `cloudflared` upgraded to 2026.10.5 on all three connectors and the NAS tunnel put behind Cloudflare Access (2026-10-28, [runbook](../runbooks/upgrading-cloudflared.md)).
- Docs sweep after the rename (2026-10-20 and 2026-10-21) and a full pass on 2026-10-29.

## Open

Platform and security:
- [ ] Read-only credentials for Lens and Claude Code on both clusters (a ServiceAccount with a read-only role, defined in Git, token created by hand). Lens currently uses the admin credential on the mini.
- [ ] Check the tailnet ACL: devices shared from another account must not reach the mini's port 6443.
- [ ] Tighten ufw on the Lenovo (`hosts/ubuntu-extreme/README.md`).
- [ ] Delete the stale Tailscale device entries, and confirm no DNS record still points at the deleted `home-brain` tunnel.
- [ ] Pending ADRs: ingress/DNS/TLS, NAS storage pattern, backups, FileVault, read-only access.
- [ ] Mini: VM start at boot (blocked by the FileVault decision).

Immich and the Lenovo:
- [ ] Clean up untracked files (Administration, Repair) and lower the database backup retention, after the cutover is verified.
- [ ] Storage: the Lenovo's disk was at about 82% on 2026-10-21. Plan: a second 2 TB NVMe and an online LVM extend; revisit around April 2027 or at 90% ([storage plan](../../hosts/ubuntu-extreme/README.md)). Moving originals to the NAS waits for a second copy of them and the NAS storage ADR.
- [ ] Make the library PV's declared size realistic (1Ti declared, 1.3 TB real).
- [ ] Mini apps parked at 0 (2026-11-21): find why the mini's Immich server stuck in `ContainerCreating` (check the NVMe `hostPath` `/mnt/immich-library` in the Lima VM first) before scaling anything back up.
- [ ] Mini standby refresh for Immich: upgrade the mini to the Lenovo's version, NAS to NVMe in the right direction, DB restore on a clean Postgres volume, then a tested failover and failback (ADR 0004).
- [ ] Test a restore of the library from the nightly job's NAS copy.

Notes stack:
- [ ] SilverBullet removal (2026-11-23): tunnel route and DNS record, Tailscale devices, the host backup timer, and the files it left in the vault folder root ([silverbullet.md](../services/silverbullet.md), "Retired").
- [ ] Syncthing: back up `/srv/syncthing/config`. Obsidian vault: decide on a nightly NAS copy.
- [ ] TheOracle (2026-12-08) replaces Zion: migrate notes, then remove the Zion mount and `vault/Zion` ([obsidian.md](../services/obsidian.md)).
- [ ] Oracle MCP ([ADR 0012](../decisions/0012-claude-access-to-theoracle-via-mcp.md), [oracle-mcp.md](../services/oracle-mcp.md)): parked at 0 replicas on 2026-12-09, learning goal met; the open items in the service doc wait until it is turned back on. History: `markdown-vault-mcp` `v8.0.0` chosen; manifests, Caddy meter, NetworkPolicy, PodMonitor, alert rules and dashboard written 2026-12-08; deployed and tested on localhost 2026-12-09. Next: enable the rules and dashboard once the metric names are confirmed, Cloudflare Access and the tunnel route (done 2026-12-09), the claude.ai connector (connected 2026-12-09) and Project. The three pre-build checks are answered in the service doc (state in `/data/state`, never in the vault; running as UID 1000 skips the entrypoint's chown; read-only root filesystem with `emptyDir` for `/data/state` and `/tmp`, to confirm at the first run).

Monitoring ([ADR 0010](../decisions/0010-monitoring.md), [service doc](../services/monitoring.md)):
- [ ] Telegram alerting (noted 2026-12-09): the owner reports Telegram is not set up, while monitoring.md says stage 2 delivered it. Check whether `alertmanager-config.sops.yaml` holds a real bot token and chat ID and whether messages arrive, then fix the docs or finish the setup ([secrets/README.md](../../infrastructure/extreme/monitoring/secrets/README.md), "Telegram"). Until then the Oracle MCP alerts (`OracleMcpAccessed`, `OracleMcpRejected`) are visible only in Grafana, under Alerting.
- [ ] Stage 3: Immich and backup-job metrics (the NAS jobs must write a last-success timestamp), dashboards in Git.
- [ ] Stage 4: the mini, the overview dashboard over both data sources, the dead-man's switch.
- [ ] Later: read-only Telegram bot, logs (Loki), file browsing, the web scraper.

Plex to `extreme` ([ADR 0013](../decisions/0013-plex-on-extreme.md), [plex.md](../services/plex.md)):
- [ ] Layer 1: cold backup of the mac's Plex data and plist to `ZionLabs/Plex/Backup/mac-cold-<date>/`, before anything else.
- [ ] Layer 2: "Sync My Watch State and Ratings" on for every account, several days before the cutover.
- [ ] Phase 2: manifests on the tailnet test endpoint (image, networking choice, NodePort, claim token handling); not listed in `apps/extreme/kustomization.yaml` until approved.
- [ ] Phase 3: nightly `/srv/plex` to NAS job.
- [ ] Gates: second NVMe installed; rehearsal with the cold backup on the test instance; two hardware transcodes while Immich ML runs.
- [ ] Cutover, soak about 2 weeks, restore test from the NAS copy, retire the mac's Plex.

Mac mini host:
- [ ] Jellyfin: decide its future (move to `extreme` too, keep native on the mini, or drop). Until then: confirm how it starts, where its config and media live, and how it is backed up (`hosts/macos-mini/`).
