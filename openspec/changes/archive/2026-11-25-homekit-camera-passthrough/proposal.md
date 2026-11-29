# Proposal

## Why

The three Frigate cameras (`bedroom`, `livingroom`, `office`) have no HomeKit
exposure at all today, and the CPU budget that would be needed to transcode
their streams for HomeKit does not exist on the Pi-class cluster nodes — but it
is not needed: the cameras already publish H.264 (Main profile) into Frigate's
go2rtc restream, so HomeKit can re-multiplex the stream untouched
(`video_codec: copy`) at near-zero CPU cost.

Two live findings make the exact shape of the seed important (both verified
against the source running in the `homeassistant-0` pod, HA 2026.11.0):

- HomeKit **accessory mode exposes exactly one entity per `homekit:` entry**
  (`homekit/__init__.py`: "Create a single HomeKit accessory (accessory
  mode)"), and HA's own bridge logs warn that camera entities belong in
  accessory mode "for best performance, and to prevent unexpected
  unavailability". Three cameras therefore need three entries on three
  distinct HAP ports (the config schema requires unique names and ports).
- The camera entities' `stream_source` is currently unusable for ffmpeg
  consumers: the Frigate integration option `rtsp_url_template` is set to
  `http://frigate.frigate.svc.cluster.local:8555` (no camera path, HTTP not
  RTSP), which HomeKit would try to feed to ffmpeg. HomeKit's `entity_config`
  accepts a per-entity `stream_source` override, so the seed can point each
  accessory directly at the camera's in-cluster go2rtc RTSP restream
  (`frigate.frigate.svc.cluster.local:8554`, verified reachable from the HA
  pod) without touching the Frigate integration options.

The go2rtc producers for all three cameras carry **video only** (H.264, no
audio track), so the template's `support_audio: true` would be wrong for this
environment; the seed sets `support_audio: false`.

## What Changes

- The bootstrap seed (`bootstrapConfig.configuration` in `values.yaml`) gains a
  `homekit:` block: one `mode: accessory` entry per Frigate camera —
  `camera.bedroom_bedroom` (port 51827), `camera.living_room_livingroom`
  (port 51828), `camera.office_office` (port 51829) — each with
  `video_codec: copy`, `support_audio: false`, and an explicit `stream_source`
  pointing at `rtsp://frigate.frigate.svc.cluster.local:8554/<camera>`.
- Traffic profile stays LAN-local and in-cluster only: with the chart's
  default `hostNetwork: true` the mDNS announcements (UDP 5353) and the three
  HAP ports bind on the node for LAN clients to pair; the RTSP pull travels
  cluster-internal DNS to the Frigate service; nothing is exposed through the
  ingress, no cloud relay is involved, and no entity other than the three
  cameras is included in any filter.

## Capabilities

### New Capabilities

(none)

### Modified Capabilities

- `homeassistant-chart`: new "HomeKit camera passthrough seed" requirement
  under the bootstrap-seeding capability area — what the seed must contain and
  what traffic profile it must keep.

## Impact

- **Code**: `charts/homeassistant/values.yaml` (`bootstrapConfig.configuration`
  content only — no key renames, no template changes, no StatefulSet changes).
- **Tests**: `tests/test-chart.sh` — seed rendering checks (three accessory
  entries, copy codec, video-only audio, in-cluster stream sources, ports).
- **Live cluster** (user-approved, separate step): append the same block to the
  live `/config/configuration.yaml` and restart the StatefulSet — the seed
  only applies to first boot on an empty `/config`.
- **Pairing note**: after the restart each camera is paired from the Apple
  Home app via HA's pairing QR (Settings → Devices & Services → HomeKit);
  nothing else changes on the install.
- **Downgrade/rename caveat (documented)**: the filter targets the current
  Frigate entity IDs verbatim; if the cameras are ever re-added under
  different entity IDs, the seed (and the live config) must be updated or the
  accessories expose nothing.
