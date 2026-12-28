# LoRa Mesh Monitor

Offline-first Android application for monitoring a LoRa mesh network through Bluetooth Low Energy.

## Direction

- ESP32 hardware family, initially accounting for LilyGO T-Beam and Heltec.
- MeshCom protocol direction over BLE.
- Capacitor-based Android application with a native BLE integration.
- Local-first storage; core use does not require an account or internet access.
- User-controlled choice between local-only use and public sharing.
- Public data limited to explicitly approved anonymized or aggregated information.

## Planned monitoring

- Mesh node overview and last-seen status.
- RSSI/SNR link metrics where available.
- Local event and message history.
- Network statistics and trends.
- Coverage map with privacy controls.

## Project status

**Milestone 0.1 — architecture definition.** The project is currently documenting architecture, data structures, BLE/protocol boundaries, privacy rules, and the roadmap. The planned features are not yet implemented or hardware-verified.

See [docs/PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md) for confirmed decisions, architecture, milestones, and development rules.

## Contributions and workflow

Development uses feature branches and Pull Requests. Changes are not merged without the project owner's explicit approval.
