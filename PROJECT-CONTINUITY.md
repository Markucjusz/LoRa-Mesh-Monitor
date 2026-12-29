# Project Continuity — LoRa Mesh Monitor

Last updated: 2026-12-30
Repository: https://github.com/Markucjusz/LoRa-Mesh-Monitor
Current work branch: `feature/0.1-architecture`
Milestone: 0.1 — architecture and foundations

## Confirmed decisions
- Public repository; do not place private device data, credentials, raw private logs or exact personal coordinates in it.
- Primary test hardware: Heltec V4 with external LoRa antenna and GPS.
- MeshCore is first protocol priority because it is currently receiving more activity in the user's setup.
- Meshtastic remains in scope as a later independent adapter.
- Android-first, offline-first direction; Capacitor/native BLE are candidates, not yet verified.
- User chooses local-only or public sharing. Public sharing must be opt-in and sanitized on-device.
- Feature branches and PRs; never merge without the user's explicit approval.
- Avoid Codespaces costs where local tools and GitHub API are sufficient.

## Current repository state
- `main` contains the initial README.
- `feature/0.1-architecture` contains an expanded README and project context.
- Architecture, data model, privacy and roadmap documents are being added in this milestone.
- No application implementation has been claimed.
- No physical Heltec V4 integration or firmware compatibility has yet been verified.

## Next actions
1. Review the architecture documents in the Draft PR.
2. Confirm exact Heltec V4 revision and firmware/build.
3. Determine what connection interface the installed firmware exposes.
4. Capture sanitized MeshCore sample data and document GPS exposure.
5. Finalize adapter contract and data model based on evidence.
6. Start milestone 0.2 only after the hardware interface is understood.

## Verification discipline
Record what was tested, on which device/firmware, and what remains unknown. Do not call a parser or transport functional based only on documentation or mocks.
