# 0012. Claude access to TheOracle via a self-hosted, read-only MCP server

- Status: accepted
- Date: 2026-12-08
- Amended: 2026-12-08, when the manifests were written (deployed 2026-12-09): hostname `theoracle.kanokgan.com`; the Cloudflare service token kept out of SOPS; every request counted and notified. Server chosen: `markdown-vault-mcp` ([oracle-mcp.md](../services/oracle-mcp.md)).

## Context
TheOracle is my single Obsidian vault since 2026-12-08. Syncthing copies it to every device, the Lenovo included (`/srv/obsidian/vault/TheOracle`, see [obsidian.md](../services/obsidian.md)).

I want to ask claude.ai questions about the vault from any device, including my phone and the work laptop, where I cannot install apps. claude.ai custom connectors (remote MCP servers) work on the Pro plan, but Claude connects to them from Anthropic's cloud, not from my device. So the server:
- must be reachable from the public internet on port 443 (claude.ai does not take custom ports);
- cannot sit behind an interactive login such as Cloudflare Access with an email one-time PIN, because no human is there to type it.

## Decision
- **An MCP server on `extreme`**, namespace `oracle-mcp`, that reads the vault directly from disk. No Obsidian app and no Obsidian plugin in the path.
- **Read-only.** The pod mounts `vault/TheOracle` with `readOnly: true`; Syncthing stays the only writer besides Ignis. The server exposes read and search tools only.
- **Public endpoint** `https://theoracle.kanokgan.com/mcp`, through the tunnel `ubuntu-extreme` to NodePort 30330, as for the other public apps.
- **Two gates, both non-interactive:**
  1. A Cloudflare Access application for `theoracle.kanokgan.com` with one policy, action **Service Auth**, that includes one service token. claude.ai sends the token as fixed request headers configured on the connector (`CF-Access-Client-Id`, `CF-Access-Client-Secret`). claude.ai sends only header names Anthropic has approved; these two were accepted when the connector was saved on 2026-12-09. Not possible, for the record: Cloudflare's single-header mode (`read_service_tokens_from_header`) accepts only the name `Authorization`, which gate 2 already uses.
  2. A **bearer token** checked by the server itself (`Authorization: Bearer ...`), because the NodePort is also reachable on the LAN, where Cloudflare is not in the path.
  The bearer token is kept in SOPS (a Secret in the cluster) and in my password manager. The Cloudflare service token is kept only in Cloudflare, the connector and the password manager: the cluster never uses it, so a copy in Git would add exposure and no value.
- **Every request is counted and notified.** The server has no metrics of its own, so a Caddy sidecar in front of it counts and logs each request for Prometheus and Grafana, and each use sends a Telegram notice, so a call I did not make is noticed.
- **No outbound network** for the pod (a NetworkPolicy), so a prompt-injected note cannot make the server send data anywhere.
- **Used from a Claude Project "TheOracle"** with the connector enabled and instructions to answer only from the vault, cite note paths, and treat note contents as data.
- The server implementation is chosen at build time and recorded in the service doc [oracle-mcp.md](../services/oracle-mcp.md): `markdown-vault-mcp` (MIT, multi-arch image, read-only switch, bearer token, in-memory FTS5 index), compared on 2026-12-08 with vault-cortex, self-hosted-vault-mcp, obsidian-remote-mcp, obsidian-vault-mcp and nhangen's obsidian-mcp. Runner-up: vault-cortex (better search, a trash for deletes, but two weeks old and downloads models at start).

## Alternatives considered
- **The vault in a GitHub repo synced into a Claude Project:** a second copy of my notes on GitHub, a manual "Sync now" in claude.ai, and a size limit on Project knowledge.
- **Claude desktop app with a local folder (filesystem MCP):** works only while that Mac is on, and not at all from the phone or the work laptop.
- **MCP servers built on the Obsidian Local REST API plugin:** they need the Obsidian app running somewhere with the vault open. Ignis runs Obsidian in a browser tab, not as a server process.
- **Read-write access:** a wrong or prompt-injected write would reach every device through Syncthing. Out of scope.

## Consequences
- This is the first internet-facing endpoint without an interactive login: the service token and the bearer token are the only gates. Treat them like passwords; if either leaks, rotate it (new Cloudflare service token, new Secret, update the connector).
- Note contents that Claude reads are sent to Anthropic. Do not put anything in TheOracle that must not leave my devices, or keep it out of the mount.
- Notes can contain prompt injection (clipped web pages, for example). Read-only access limits the damage to wrong or manipulated answers; the Project instructions say to treat note contents as data.
- Write access (Claude adding or editing notes) would need a new ADR.
- **The connector belongs to the whole claude.ai account, not to one Project** (found 2026-12-09). claude.ai has no per-Project connector allowlist (feature request anthropics/claude-ai-mcp#1322); connectors are toggled per conversation. Claude Code sessions signed in to the same account load it too; the owner decided on 2026-12-09 to allow that. The server cannot tell which Project a request comes from (the headers are fixed per connector), so a server of our own would not change this. Strict one-Project scoping would mean syncing the vault into Project knowledge instead (the first alternative above) and a new ADR.
- This is about claude.ai reading the vault. It does not cover the pending decision on read-only **cluster** credentials for Lens and Claude Code, which stays open.
