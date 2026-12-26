# CLAUDE.md

This repo is public. It collects evidence for amdgpu GPU hangs and display problems on a Framework Desktop (Strix Halo, gfx1151) running CachyOS.

## Redact personal data before committing

Before committing logs or system info, scrub them:

- Drop firewall lines (`[UFW BLOCK]`). They contain LAN IP addresses and MAC addresses.
- Replace the machine's hostname with `hostname` in journal lines.
- Redact disk UUIDs (`rd.luks.uuid=`, `root=`) as `<redacted-uuid>`.
- Leave out usernames, home directory paths, email addresses, serial numbers, Tailscale or other network details, and public IP addresses.

Filter journal excerpts to the lines that matter (amdgpu, drm, kwin_wayland and similar) and don't commit raw `journalctl` dumps. Check with `git grep` for IP addresses, `MAC=` and the hostname before committing.

Devcoredumps (`logs/devcoredumps/`) contain only GPU state and can be committed as is.

## Layout

- `README.md`: findings, timeline, likely root causes and next steps. Keep the summary at the top current.
- `logs/`: filtered kernel and compositor logs and devcoredumps.
- `system/`: hardware and package info.
- `forum-post-*.md`: drafts for posting elsewhere.
