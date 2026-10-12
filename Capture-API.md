# Capture API

The receiver implements a local API for immutable capture uploads, snapshots, history and exports. There is no CAN transmission or vehicle-control endpoint.

## Authentication and origins

When `BEELINK_TOKEN` is configured, every `/api/` request requires `Authorization: Bearer <token>`. Tokens must not be placed in URLs. Cross-origin browser requests are disabled; use the dashboard served by the receiver.

## Endpoints

| Endpoint | Purpose |
| --- | --- |
| `POST /api/ingest` | Validate and commit a batch of samples atomically |
| `GET /api/devices` | Stored device IDs, sample counts and last capture time |
| `GET /api/snapshot?device=ultra-bee` | Latest reading per signal, each with its own age and evidence |
| `GET /api/captures?device=ultra-bee&limit=50` | Stored capture summaries |
| `GET /api/history?device=ultra-bee&limit=1000` | Bounded history with a `next_before` cursor |
| `GET /api/export.jsonl?device=ultra-bee` | Complete normalized raw and decoded capture export |
| `GET /api/export.csv?device=ultra-bee` | Decoded numeric readings and metadata |

History pagination uses database row IDs, not timestamps. Supply the returned cursor as `before` for earlier inserted records.

## Sample contract

Uploads contain a `samples` array of 1–200 samples, with a two-megabyte request limit. All samples validate before the transaction commits. A validation or identity conflict stores none of that batch.

Each sample requires schema version 1, stable `device_id`, unique `capture_id`, immutable integer `sequence`, timezone-qualified capture timestamp, source, variant and decoder version. It must contain at least one numeric signal or classical CAN data frame. `demo` source is rejected.

Signal values must include confidence and evidence. Raw frames preserve ID, standard/extended format, DLC, bytes and optional capture time. Version 1 does not represent CAN FD, RTR or error frames. Unknown IDs remain useful raw evidence.

Identity is `(device_id, capture_id, sequence)`. An unchanged retry receives `duplicate`; conflicting content with the same identity rejects the batch. Acknowledgements are returned only after database commit.

## Capture overview semantics

The summary limit defaults to 50, is clamped to 1–100 and rejects a non-integer value. Results are scoped to the selected device and ordered by latest capture timestamp.

Each result includes capture ID, sample count, first/last timestamps, elapsed duration, first/last sequence and missing sequences. Missing sequences are holes inside the observed range; they do not count missing data outside it or establish CAN packet loss.

## Decoder limits

The supplied `protocol.json` is deliberately empty. An explicit variant-specific profile can decode byte-aligned values; arbitrary bitfields, multiplexing, checksums and full DBC interpretation are not implemented. Changes affect new ingests, not existing archives or duplicate retries.

The [full API contract](https://github.com/treveansalt/project-bee-link/blob/main/app/docs/api.md) defines exact fields, normalized signal names, timestamps and examples. Treat it as the implementation reference when writing a producer.