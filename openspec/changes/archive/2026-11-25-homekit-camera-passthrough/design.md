# Design

## Context

HomeKit camera exposure for the three Frigate cameras, with H.264 passed
through untouched (the Pi-class nodes cannot afford transcoding, and the
cameras already publish H.264 into Frigate's go2rtc restream). All decisions
below were verified against the source running in the `homeassistant-0` pod
(2026.11.0) rather than from web knowledge, per repo guidance.

## Decisions

### Three `mode: accessory` entries, not one bridge

HomeKit accessory mode exposes exactly one entity per `homekit:` entry
(`homekit/__init__.py`: "Create a single HomeKit accessory (accessory
mode)"), and HA logs an explicit warning when a camera lands in a bridge
("For best performance, and to prevent unexpected unavailability, create and
pair a separate HomeKit instance in accessory mode for this entity"). The
config schema (`_has_all_unique_names_and_ports`) requires unique names and
ports, so the three entries use ports 51827/51828/51829 and per-camera names.
Side effect worth having: each camera pairs as a standalone accessory in the
Apple Home app instead of living inside a bridge.

### Per-entity `stream_source` override instead of fixing Frigate options

The Frigate integration's `rtsp_url_template` option currently renders to
`http://frigate.frigate.svc.cluster.local:8555` — no camera path, HTTP not
RTSP — which is unusable as an ffmpeg input. Rather than mutate the Frigate
config entry (a live-cluster operation outside the chart, and the template
also has nothing to do with the frontend, which streams via WebRTC through
the Frigate API proxy), the seed sets `stream_source` in each entry's
`entity_config`. HomeKit prefers it over the camera's own stream source
(`type_cameras.py` `_async_get_stream_source` checks it first; the key is
schema-allowed at entity level per `util.py`). The value targets the
in-cluster go2rtc RTSP service — `rtsp://frigate.frigate.svc.cluster.local:8554/<camera>`
— verified reachable from the HA pod, keeping the pull inside the cluster.

### `support_audio: false`

The user's sketch said `support_audio: true`, but the go2rtc producers for
all three cameras advertise `video, recvonly, H264` only — there is no audio
track to pass. Negotiating audio would add failure modes and zero benefit;
`false` is the correct value for this environment. If a camera later gains an
AAC-capable audio track, flipping it to `true` is a one-line change.

### Static seed text, not a template-rendered block

The homekit block is environment config (camera names, cluster DNS), not
chart-computed wiring like the `http:` block (which is rendered from
`ingress.trustedProxies`). It belongs in `bootstrapConfig.configuration`
verbatim — no new values keys, no StatefulSet changes, no contract impact
with the installer lane.

### Traffic profile

With the chart's default `hostNetwork: true`, HA binds the node's network:
mDNS (UDP 5353) and the three HAP ports are LAN-local discovery/pairing
surface, the RTSP pull stays on cluster DNS, and nothing goes through the
ingress or any cloud relay. No NetworkPolicy is added — the exposure is
exactly the intended HomeKit surface, and the chart ships no default deny
policy to anchor exceptions to.

## Risks / trade-offs

- **Entity-ID coupling**: the filters pin today's entity IDs
  (`camera.bedroom_bedroom`, `camera.living_room_livingroom`,
  `camera.office_office`). If the cameras are re-created under other IDs, the
  accessories silently expose nothing until the seed/live config is updated.
  Accepted — documented in the spec delta; the IDs are stable under the
  Frigate integration's registry behavior (verified: delete → instant
  re-create with the same IDs).
- **Live config drift**: the seed only affects first boot; the live install
  gets the same block appended by hand (user-approved operation) and can
  drift from the seed. Accepted — this is already how the seed works for all
  bootstrap config.
- **Port collisions on the node**: 51827–51829 bind on the host network; they
  are unassigned on this cluster (k3s API 6443, traefik 80/443, etc.).
