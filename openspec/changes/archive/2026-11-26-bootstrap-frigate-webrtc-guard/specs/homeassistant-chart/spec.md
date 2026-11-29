## ADDED Requirements

### Requirement: Frigate WebRTC guard

The chart MUST repair the Frigate integration's config entry on every boot by
disabling its WebRTC passthrough (`options.enable_webrtc`), because the
passthrough hands browsers ICE candidates from Frigate's go2rtc — pod-network
IPs unreachable from LAN browsers — which makes every camera card in the Home
Assistant frontend fall back to a static thumbnail. The repair MUST be
idempotent, MUST NOT overwrite anything when there is nothing to change, MUST
NOT prevent the pod from starting when the config entries file is missing or
unreadable, and MUST be disableable via a chart value.

#### Scenario: Guard enabled and the option is on
- **WHEN** the pod boots with the guard enabled and a Frigate config entry in
  `/config/.storage/core.config_entries` has `options.enable_webrtc` set true
- **THEN** the init container sets it to false, leaves a one-time backup of
  the file beside it, and exits 0

#### Scenario: Guard enabled with nothing to do
- **WHEN** the config entries file is missing, contains no Frigate entry, or
  no entry has the option enabled
- **THEN** the init container changes nothing and exits 0

#### Scenario: Guard disabled by value
- **WHEN** `frigateWebRtcGuard` is false
- **THEN** no guard init container is rendered and `/config` is untouched
