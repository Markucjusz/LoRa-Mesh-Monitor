# Data Model

Status: initial conceptual model; refine against real MeshCore samples and device capabilities.

## Entities
- **DeviceProfile** — hardware model/revision, firmware identifier/version, transport and observed capabilities. No secrets.
- **Node** — protocol-scoped node identity, display label if available, first/last seen and optional public-safe metadata.
- **Observation** — timestamped reception/visibility observation for a node, including source device and protocol.
- **SignalMeasurement** — RSSI, SNR and other radio metrics only when supplied by source data; retain units and provenance.
- **NetworkEvent** — normalized event such as packet received, node discovered, status changed or connection state changed.
- **LocationSamplePrivate** — precise local GPS position and accuracy; private storage only.
- **RangeEstimate** — calculated distance or coverage estimate, with method, inputs and confidence. Never label an estimate as a measured direct link.
- **PublicAggregate** — sanitized, aggregated record explicitly approved for sharing.

## Important distinctions
- Receiving a packet is not proof of a bidirectional connection.
- A node heard directly is not the same as a node reached through a relay.
- Missing RSSI/SNR is not zero.
- Protocol-specific fields should be retained in a versioned extension object where needed, while the shared model contains only well-defined common concepts.
- Every observation should retain protocol, source device, timestamp and parsing provenance.

## Suggested identifiers and relationships
Use locally generated stable record IDs. Scope node identifiers by protocol and keep raw identifiers in local storage. Observations reference a node and device profile. Signal measurements reference an observation. Location samples are linked locally where permitted, not embedded in public records.

## Retention and migration
Define retention limits before implementation. Use versioned schema migrations. Export/import must be versioned and validated; backup restoration must not silently overwrite existing local data.
