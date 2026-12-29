# Architecture

Status: proposed architecture for milestone 0.1. Hardware and firmware integration remain unverified.

## Principles
- Offline-first: local data is the source of truth.
- Modular: transport, protocol, domain, storage, analytics and UI are separate.
- Protocol-neutral domain model, without pretending MeshCore and Meshtastic expose identical capabilities.
- Privacy by default: precise location and raw identifiers remain local.
- Hardware claims must be backed by tests on the actual device.

## Logical layers
1. **Device transport** — connection lifecycle, capability discovery and byte/message delivery. BLE is a candidate only; confirm actual firmware support first.
2. **Hardware profile** — board identity, firmware version, GPS source and radio capabilities.
3. **Protocol adapters** — independent MeshCore and Meshtastic adapters.
4. **Parser/normalizer** — validate protocol-specific data and map supported fields into domain events.
5. **Domain services** — node registry, observations, event history, metrics, privacy classification.
6. **Persistence** — local database, schema migrations and retention policies.
7. **Application/UI** — dashboard, node detail, history, analytics, map and settings.
8. **Sharing/export** — explicit opt-in export of reviewed, sanitized data.

## Initial platform direction
Android-first application. Capacitor is a candidate shell; native BLE capability may require a dedicated plugin. Select the final stack after the Heltec V4 connection proof of concept. A browser/PWA must not be assumed to have unrestricted BLE or background access.

## Adapter contract (conceptual)
An adapter should expose:
- protocol identifier and adapter version;
- supported capabilities;
- parse/validate operations for received data;
- normalized events with source and timestamp metadata;
- clear distinction between unsupported, missing and measured values.

Transport adapters must not contain protocol-specific business logic. UI must not parse raw packets.

## First hardware validation
Record exact Heltec V4 revision, firmware/build, active protocol, connection mode, BLE services/characteristics or other exposed interface, GPS data source, and representative sanitized samples. Do not store private keys, exact private coordinates or message contents in public fixtures.
