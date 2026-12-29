# Roadmap

All milestones are planned. Completion means implementation and tests exist; hardware-dependent milestones additionally require physical verification.

## 0.1 — Architecture and foundations
- [x] Record primary Heltec V4 test setup (external antenna and GPS).
- [x] Set MeshCore as first protocol priority; retain Meshtastic as future support.
- [x] Define modular layers and privacy-first direction.
- [x] Add initial domain model and privacy rules.
- [ ] Verify exact board revision, firmware/build and connection capabilities.
- [ ] Validate data model and adapter contracts against sanitized real samples.
- [ ] Review and approve architecture PR.

## 0.2 — Hardware/transport proof of concept
- Verify actual connection mode and permissions on Heltec V4.
- Capture sanitized sample data and document reconnect/error behavior.
- Confirm how GPS information is exposed.
- Decide final Android/Capacitor/native integration based on evidence.

## 0.3 — MeshCore pipeline
- Implement MeshCore parser/adapter.
- Normalize node and reception observations.
- Persist locally with schema migrations.
- Add parser fixtures and tests based on sanitized samples.

## 0.4 — First usable monitor
- Node list and node detail.
- Last-seen and event history.
- RSSI/SNR where available, with provenance and units.

## 0.5 — Meshtastic foundation
- Independent Meshtastic adapter and fixtures.
- Verify on compatible firmware/hardware; do not infer compatibility from MeshCore.

## 0.6 — Analysis and coverage
- Statistics and trends.
- Map and coverage view using private location data with explicit privacy controls.
- Distinguish direct reception from relay/path information.

## 0.7 — Controlled sharing
- On-device sanitization and public preview.
- Opt-in aggregated publication and local-only mode.
- Privacy regression tests.

## Later
- Export/backup, alerts, antenna experiments, propagation insights, hardware diagnostics and community features.
