# Tasks

## 1. Chart seed

- [ ] 1.1 Add the `homekit:` block to `bootstrapConfig.configuration` in
      `charts/homeassistant/values.yaml`: three `mode: accessory` entries —
      `camera.bedroom_bedroom` (port 51827), `camera.living_room_livingroom`
      (port 51828), `camera.office_office` (port 51829) — each with
      `video_codec: copy`, `support_audio: false`, and
      `stream_source: rtsp://frigate.frigate.svc.cluster.local:8554/<camera>`,
      plus a comment documenting the passthrough rationale and the LAN-only
      traffic profile.

## 2. Tests

- [ ] 2.1 `tests/test-chart.sh`: assert the default render carries the
      `homekit:` seed — three `mode: accessory` entries, three
      `video_codec: copy` lines, `support_audio: true` absent, the three
      entity IDs, the three HAP ports, and the in-cluster `stream_source`.
- [ ] 2.2 Validate the seeded `configuration.yaml` content parses as YAML
      (session-level check during implementation; the suite's render checks
      stay grep-based to match existing style).

## 3. Gates

- [ ] 3.1 `openspec validate --all` passes.
- [ ] 3.2 Full suite green: `env PATH="$HOME/.local/bin:$PATH"
      tests/run-tests.sh`.
- [ ] 3.3 `shellcheck -x scripts/*.sh scripts/lib/*.sh tests/*.sh
      tests/stubs/*` clean.

## 4. Archive + commit

- [ ] 4.1 `openspec archive homekit-camera-passthrough --yes` (syncs the main
      spec, moves the change to `changes/archive/`).
- [ ] 4.2 One commit including the archive directory.

## 5. Live cluster (user-approved operations)

- [ ] 5.1 Append the same `homekit:` block to the live
      `/config/configuration.yaml` (read-only inspection first: tail the file,
      confirm no existing `homekit:` key).
- [ ] 5.2 Restart the StatefulSet (`kubectl rollout restart
      statefulset/homeassistant -n homeassistant`) and wait for readiness —
      never a helm upgrade kill window.
- [ ] 5.3 Verify: HA logs show the three accessories starting without config
      errors; the HAP ports listen in the pod; report pairing steps
      (Settings → Devices & Services → HomeKit QR) to the user.
