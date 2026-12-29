# Privacy and Data Handling

## Default behavior
- All observations and history are local by default.
- Public sharing is disabled until the user explicitly enables it.
- Exact GPS coordinates, location trails, raw node identifiers, private messages, credentials and raw diagnostic logs must never be published by default.
- Core monitoring must remain useful without a network connection.

## Data classes
**Private:** exact location, GPS history, raw identifiers/callsigns, message content, raw packets, local configuration and full event history.

**Potentially shareable after review:** coarse distance bands, signal-quality summaries, delayed time buckets, regional aggregates and anonymized statistics.

## Publication safeguards
1. Sharing requires explicit opt-in and a clear preview.
2. Sanitize on the device before any upload.
3. Remove exact coordinates and direct identifiers.
4. Apply aggregation, coarse spatial/time buckets and publication delay where appropriate.
5. Suppress sparse or unique records that could identify a station by correlation.
6. Never publish message content or credentials.
7. Provide a global local-only switch and a way to revoke future sharing.

Pseudonymization is not the same as anonymization. Stable pseudonymous node IDs can still enable tracking and must not be treated as automatically safe.

## Implementation tests
- Public payload contains no exact latitude/longitude.
- Public payload contains no raw node identifiers or message content.
- Sharing disabled means no network publication request is made.
- Sanitization happens before data leaves the device.
- Sparse records are withheld when aggregation is insufficient.
