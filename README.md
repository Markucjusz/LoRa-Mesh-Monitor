# LoRa Mesh Monitor

Offline-first Android application for monitoring a LoRa mesh network through a modular device and protocol integration layer.

## Current hardware and protocol focus

- **Primary test device:** the user's Heltec V4, equipped with an external LoRa antenna and a GPS module.
- **First protocol priority:** MeshCore, because it is currently the network the user receives more activity from.
- **Future protocol support:** Meshtastic remains in scope and is not being dropped.
- Keep hardware transport and protocol implementations independent so MeshCore and Meshtastic can evolve separately.

## Application direction

- Android-first application using Capacitor with a native BLE integration, subject to verification against the actual firmware/device connection capabilities.
- Local-first storage; core use does not require an account or internet access.
- User-controlled choice between local-only use and public sharing.
- Public data limited to explicitly approved anonymized or aggregated information.

## Planned monitoring

- Mesh node overview and last-seen status.
- RSSI/SNR link metrics where available.
- Local event and message history.
- Network statistics and trends.
- Coverage map using available GPS/location data, with privacy controls.

## Project status

**Milestone 0.1 — architecture definition.** The project is documenting architecture, data structures, device/protocol boundaries, privacy rules, and the roadmap. The planned features are not yet implemented or hardware-verified.

See [docs/PROJECT_CONTEXT.md](docs/PROJECT_CONTEXT.md) for confirmed decisions, architecture, milestones, and development rules.

## Contributions and workflow

Development uses feature branches and Pull Requests. Changes are not merged without the project owner's explicit approval.
