# Spec Delta — homeassistant-chart

## ADDED Requirements

### Requirement: HomeKit camera passthrough seed

The bootstrap seed MUST expose each Frigate camera to HomeKit as a
passthrough stream that is re-multiplexed, never re-encoded: one
`mode: accessory` `homekit:` entry per camera, each carrying
`video_codec: copy` and a `stream_source` that pulls the camera's H.264
restream from the in-cluster go2rtc RTSP endpoint
(`rtsp://frigate.frigate.svc.cluster.local:8554/<camera>`), so streaming to
HomeKit clients costs no transcoding CPU on the cluster nodes. Exposure MUST
stay local: only mDNS discovery (UDP 5353) and the HomeKit HAP ports reach
the LAN (bound on the node via `hostNetwork`), the RTSP pull travels
cluster-internal DNS, and no ingress, cloud relay, or entity outside the
included cameras is ever advertised.

#### Scenario: One accessory per Frigate camera

- **WHEN** the bootstrap seed is rendered for a first boot
- **THEN** the seeded `configuration.yaml` contains exactly one
  `mode: accessory` `homekit:` entry per Frigate camera
  (`camera.bedroom_bedroom` on port 51827,
  `camera.living_room_livingroom` on port 51828, `camera.office_office` on
  port 51829), each with a unique name and port, and each filter includes
  only that one camera

#### Scenario: H.264 passthrough without transcoding

- **WHEN** a HomeKit client requests a camera stream
- **THEN** every entry's `entity_config` sets `video_codec: copy` and a
  `stream_source` of
  `rtsp://frigate.frigate.svc.cluster.local:8554/<camera>`, so the camera's
  H.264 stream is copied into the HomeKit session by ffmpeg without
  re-encoding and without leaving the cluster to fetch it

#### Scenario: Audio disabled for video-only restreams

- **WHEN** a camera's go2rtc restream carries no audio track (all three
  current cameras publish video only)
- **THEN** that camera's `entity_config` sets `support_audio: false`, so
  HomeKit never negotiates an audio track that the source cannot supply

#### Scenario: Local-only traffic profile

- **WHEN** the HomeKit accessories are running
- **THEN** the only network exposure is mDNS discovery plus the three HAP
  TCP ports (51827–51829) on the host network for LAN clients, the RTSP
  stream source resolves via cluster-internal DNS to the Frigate service,
  and no HomeKit traffic traverses the ingress or leaves the LAN

#### Scenario: Entity rename requires seed update

- **WHEN** a Frigate camera is re-created under a different entity ID
- **THEN** the seed (and any live-applied copy) must be updated to the new
  ID, because a filter that matches no entity exposes no accessory
