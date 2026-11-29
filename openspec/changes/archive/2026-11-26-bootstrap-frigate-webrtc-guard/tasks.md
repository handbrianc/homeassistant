# Tasks

## 1. Chart

- [x] 1.1 Add the `frigateWebRtcGuard` value (default true) to
      `charts/homeassistant/values.yaml`, commented with the
      thumbnail-fallback mechanism and the UI escape hatch.
- [x] 1.2 Add the `frigate-webrtc-guard` init container to
      `charts/homeassistant/templates/statefulset.yaml`: the chart's pinned
      HA image, an inline python3 repair that flips `options.enable_webrtc`
      to false on every Frigate config entry (atomic replace, one-time
      backup, exits 0 on missing/corrupt file), the `config` volume mounted,
      rendered only when the value is on and independent of the bootstrap
      seeding gate.

## 2. Tests

- [x] 2.1 `tests/test-chart.sh`: default render carries the
      `frigate-webrtc-guard` init container, the `enable_webrtc` repair and
      the backup path; a render with `--set frigateWebRtcGuard=false` omits
      the container.

## 3. Validation

- [x] 3.1 `openspec validate --all` passes; full suite (`tests/run-tests.sh`)
      and shellcheck green; live pod repaired and thumbnail loop gone.
