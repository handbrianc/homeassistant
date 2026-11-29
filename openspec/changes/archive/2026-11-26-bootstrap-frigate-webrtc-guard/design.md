# Design

## Context

The Frigate integration's WebRTC passthrough (`enable_webrtc`) is broken in
this topology: Frigate's go2rtc advertises `0.0.0.0:8555`, which resolves to
the pod IP, and the integration relays SDP verbatim, so LAN
browsers can never complete ICE. HA's own live-view path (HLS stream worker /
embedded go2rtc on `:18555/tcp`) works from the LAN — verified reachable —
and is what the frontend uses with the option off. The alternative fix
(hostPort + explicit candidate in the Frigate deployment) was declined.

## Decisions

- **Per-boot repair, not first-boot seed.** Config entries are created when
  the user adds the integration in the UI — long after first boot — so
  seeding (the chart's existing bootstrap pattern) cannot cover it. A
  per-boot init container is the only automatic mechanism, and it also heals
  restored or migrated configs.
- **Value-gated, default on.** `frigateWebRtcGuard: true`. The topology
  (Frigate on the pod network, browsers on the LAN) is fixed for this
  deployment; the value is the escape hatch for anyone who later makes
  Frigate's candidates LAN-reachable or prefers managing the option in the
  UI.
- **HA image, not busybox.** The repair edits JSON; busybox has no safe JSON
  tooling. The guard reuses the chart's pinned HA image (multi-arch, already
  pulled on the node for the main container) and its python3.
- **Never blocks boot, never overwrites blindly.** Missing file, no Frigate
  entry, or option already off → no-op, exit 0. Any error → message, exit 0
  (HA surfaces real config problems itself). When it writes: one-time backup
  (`core.config_entries.bak-webrtc-guard`, only on change), then write to a
  temp file and `os.replace` — atomic, matching HA's own store writes.
- **Idempotent across boots.** The truthy check means a boot after the repair
  finds nothing to do; HA rewrites the file during runtime, but the init
  container only ever runs before HA starts.

## Non-goals

- Not fixing Frigate's go2rtc ICE candidates (declined alternative: hostPort
  + explicit candidate in the Frigate deployment).
- Not managing any other integration option — the guard touches exactly one
  known-broken setting.
