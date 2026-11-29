# Proposal

## Why

The Home Assistant frontend shows only static camera thumbnails while Frigate
streams all three cameras fine. Verified live (2026-11-26, HA 2026.11.0,
integration v5.15.7): with the integration's `enable_webrtc` option on, the
frontend's WebRTC offers are proxied to Frigate's go2rtc, whose ICE candidates
resolve to Frigate's pod IP (10.42.x.x) — unreachable from LAN browsers. The
integration's candidate handler is a pure SDP passthrough, so ICE never
completes (offers answered HTTP 200, zero WebRTC consumers in go2rtc), and
every camera card falls back to the entity picture while HA polls
`/api/<cam>/latest.jpg` every 10 s. With the option off, HA serves the live
view itself (HLS / its embedded go2rtc on LAN-reachable ports) — applied live,
and the thumbnail polling loop stopped immediately.

The live fix (`enable_webrtc: false` in the config entry) lives in
`/config/.storage/core.config_entries` on the PVC — `helm upgrade` never
touches it, but a fresh install or a config restore can reintroduce the
broken setting. The config entry only exists after the user adds the
integration in the UI, so first-boot seeding cannot cover it; the chart
carries the fix as a per-boot, idempotent repair instead.

## What

- A `frigateWebRtcGuard` chart value (default true) gating a
  `frigate-webrtc-guard` init container that flips `options.enable_webrtc`
  to false on every Frigate config entry before HA starts (atomic write,
  one-time backup, never blocks boot).
- Render assertions in `tests/test-chart.sh` for both value states.
