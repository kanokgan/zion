# windows-homepc

**Status: planned, learning only (2026-12-11).** A Windows 11 gaming PC, planned as a small local-LLM host for learning how to run and manage local models. Not part of either cluster, and nothing on `extreme` or `mini` may depend on it.

## Hardware

| | |
|---|---|
| GPU | NVIDIA GeForce RTX 4060, 8 GB VRAM (about 1.8 GB used by the desktop at idle) |
| RAM | 32 GB |
| Disk | C:, about 1 TB (about 207 GB free on 2026-12-11) |
| OS | Windows 11 Pro |

## Role and constraints

- **A tool, not a service.** It is only on when it is being used, so it gets no monitoring alerts and no backups: its only data is models, which can be downloaded again.
- **Gaming comes first.** A loaded model holds VRAM; it must be unloaded before playing.
- **Tailnet only, never public.** A local LLM server's API usually has no authentication.
- About 6 GB of VRAM is usable, so models up to about 8B parameters at 4-bit quantization run fully on the GPU; larger ones spill into system RAM and slow down.

How the LLM server is installed and exposed is still being worked out; it will be recorded in an ADR and in this folder once decided.

## Working on the repo from this PC

`jq` is not installed here, so the Bash guard in `.claude/hooks/` blocks every shell command. Install it (`winget install jqlang.jq`) to run `kustomize build` and the other checks from this PC.
