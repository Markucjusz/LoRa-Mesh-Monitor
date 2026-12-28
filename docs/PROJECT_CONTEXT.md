# LoRa Mesh Monitor — Project Context

Last updated: 2026-12-28
Status: architecture definition (0.1)
Current working branch: `feature/0.1-architecture`

## Purpose

Build an offline-first monitoring application for a LoRa mesh network. The application should help the user inspect nearby and known nodes, understand link quality and network activity, review history and statistics, and explore coverage on a map.

## Confirmed decisions

### Current hardware
- Primary physical test device: the user's Heltec V4.
- The current setup includes an external LoRa antenna and a GPS module.
- Do not treat T-Beam as the current test device. Other boards may be considered later, after the primary setup is working.
- Verify the exact board revision, GPS interface, firmware build, and available connection services before implementing hardware-specific behavior.

### Protocol strategy
- **MeshCore is the first implementation priority**, because it is currently the network from which the user receives more activity.
- **Meshtastic remains a planned protocol target** and must not be excluded from the architecture or roadmap.
- MeshCore and Meshtastic are distinct protocol/firmware ecosystems. Do not assume their packet formats, BLE services, configuration flows, or device behavior are interchangeable.
- Implement separate protocol adapters/parsers over a shared normalized domain model.
- Keep the device/transport layer separate from protocol-specific parsing so connection handling and protocol support can evolve independently.
- Confirm the actual Heltec V4 firmware connection mode and BLE capabilities on the physical device before locking the transport implementation.

### Application
- Android-first application direction using Capacitor; native BLE integration is a candidate, subject to verification against the actual firmware/device connection capabilities.
- Offline-first: local database is the primary source of truth.
- No user accounts required for core operation.
- Keep protocol parsing separate from UI and persistence.

### Data and privacy
- User chooses whether information remains local or is published publicly.
- Private node identifiers, precise locations, and raw logs stay local by default.
- GPS coordinates and location history are sensitive operational data: never publish them by default.
- Public sharing must be opt-in and limited to anonymized or aggregated data.
- The application must remain useful without internet access.

## Planned capabilities

1. Node overview: known/nearby nodes and last-seen status.
2. Link quality: RSSI and SNR where available from the protocol/device.
3. Event and message history with local retention.
4. Network statistics and trends.
5. Coverage map based on available GPS/location data, with privacy controls.
6. Explicit local/public sharing settings.
7. Protocol selection/status, initially focused on MeshCore with Meshtastic support planned.

These are product goals, not a claim that the features are already implemented.

## Architecture direction

- **Device/transport layer:** connection lifecycle and transport capabilities supported by the actual firmware/device (BLE is a candidate, not yet hardware-verified).
- **Hardware profile:** Heltec V4 capabilities, GPS source/interface, radio metadata, and firmware/device identification.
- **Protocol adapters:** separate MeshCore and Meshtastic implementations.
- **Protocol layer:** protocol-specific framing, parsing, validation, and conversion into normalized domain events.
- **Domain layer:** nodes, observations, link metrics, events, location samples, and privacy classification.
- **Storage layer:** local-first database and migrations.
- **Application/UI layer:** dashboards, node details, history, statistics, map, and settings.
- **Publication layer:** optional export/synchronization of approved anonymized or aggregated data only.

Avoid coupling the UI directly to transport characteristics or raw protocol packets. Do not force MeshCore and Meshtastic into a falsely identical feature set; represent protocol-specific capabilities explicitly.

## Milestone 0.1 — architecture

- [x] Record the current Heltec V4 test hardware and its external antenna/GPS setup.
- [x] Set MeshCore as the first protocol priority while retaining Meshtastic in scope.
- [x] Define separate protocol adapters and a shared normalized domain model as the architectural direction.
- [ ] Verify exact Heltec V4 revision, firmware version/build, and available connection modes.
- [ ] Verify how GPS data is exposed by the current hardware/firmware.
- [ ] Define normalized data model and retention rules.
- [ ] Define transport and protocol adapter contracts.
- [ ] Define privacy/publication rules in testable form.
- [ ] Review documentation in a Draft Pull Request.

## Next milestones (proposed)

- **0.2 — hardware/transport proof of concept:** connect to the actual Heltec V4 using the connection mode exposed by the installed firmware; document captured capabilities and sample data safely.
- **0.3 — MeshCore data pipeline:** implement and test the MeshCore adapter, normalized node observations, and local persistence.
- **0.4 — first usable monitor:** node list, details, RSSI/SNR, last-seen and event history.
- **0.5 — Meshtastic compatibility foundation:** implement a separate adapter and verify it independently on compatible firmware/device setup.
- **0.6 — analysis:** statistics, trends and map/coverage view using GPS/location data with privacy controls.
- **0.7 — controlled sharing:** opt-in anonymized/aggregated publication.

Milestones may be refined after the hardware/protocol proof of concept.

## Development and safety rules

- Work on feature branches and submit Pull Requests for review.
- Do not merge a Pull Request without the project owner's explicit approval.
- Do not publish private identifiers, exact private locations, GPS traces, or raw logs by default.
- Do not claim compatibility with a board, firmware, protocol, or transport until tested on real hardware.
- Keep documentation and this context file updated as decisions change.

## Current repository state

The repository is public. This branch contains architecture documentation. No application implementation or hardware compatibility has been verified yet.
