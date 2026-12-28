# LoRa Mesh Monitor — Project Context

Last updated: 2026-12-28
Status: architecture definition (0.1)
Current working branch: `feature/0.1-architecture`

## Purpose

Build an offline-first monitoring application for a LoRa mesh network. The application should help the user inspect nearby and known nodes, understand link quality and network activity, review history and statistics, and explore coverage on a map.

## Confirmed decisions

### Hardware and connection
- Target hardware family: ESP32.
- Initial device families to account for: LilyGO T-Beam and Heltec.
- Phone connection: Bluetooth Low Energy (BLE).
- Firmware/protocol direction: MeshCom over BLE.
- Keep hardware-specific communication behind adapters so additional ESP32 boards can be added without rewriting application logic.

### Application
- Android-first application using Capacitor with a native BLE integration.
- Offline-first: local database is the primary source of truth.
- No user accounts required for core operation.
- Keep protocol parsing separate from UI and persistence.

### Data and privacy
- User chooses whether information remains local or is published publicly.
- Private node identifiers, precise locations, and raw logs stay local by default.
- Public sharing must be opt-in and limited to anonymized or aggregated data.
- The application must remain useful without internet access.

## Planned capabilities

1. Node overview: known/nearby nodes and last-seen status.
2. Link quality: RSSI and SNR where available from the protocol/device.
3. Event and message history with local retention.
4. Network statistics and trends.
5. Coverage map based on available location data, with privacy controls.
6. Explicit local/public sharing settings.

These are product goals, not a claim that the features are already implemented.

## Architecture direction

- **BLE transport layer:** connect, reconnect, discover services/characteristics, exchange data.
- **Device adapters:** board-specific capabilities and BLE details for T-Beam, Heltec, and future devices.
- **Protocol layer:** MeshCom framing, parsing, validation, and normalized domain events.
- **Domain layer:** nodes, observations, link metrics, events, and privacy classification.
- **Storage layer:** local-first database and migrations.
- **Application/UI layer:** dashboards, node details, history, statistics, map, and settings.
- **Publication layer:** optional export/synchronization of approved anonymized or aggregated data only.

Avoid coupling the UI directly to BLE characteristics or raw MeshCom packets.

## Milestone 0.1 — architecture

- [x] Record confirmed hardware, connectivity, protocol direction, and privacy principles.
- [ ] Define normalized data model and retention rules.
- [ ] Define BLE adapter contract and protocol parser boundaries.
- [ ] Define privacy/publication rules in testable form.
- [ ] Review documentation in a Draft Pull Request.

## Next milestones (proposed)

- **0.2 — technical proof of concept:** BLE connection and safe capture/inspection of MeshCom data from supported hardware.
- **0.3 — core data pipeline:** parser, normalized node observations, local persistence.
- **0.4 — first usable monitor:** node list, details, RSSI/SNR, last-seen and event history.
- **0.5 — analysis:** statistics, trends and map/coverage view.
- **0.6 — controlled sharing:** opt-in anonymized/aggregated publication.

Milestones may be refined after the hardware/protocol proof of concept.

## Development and safety rules

- Work on feature branches and submit Pull Requests for review.
- Do not merge a Pull Request without the project owner's explicit approval.
- Do not publish private identifiers, exact private locations, or raw logs by default.
- Do not claim compatibility with a board or firmware until tested on real hardware.
- Keep documentation and this context file updated as decisions change.

## Current repository state

The repository is public. This branch contains the initial architecture documentation. No application implementation or hardware compatibility has been verified yet.
