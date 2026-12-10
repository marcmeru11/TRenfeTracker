# Renfe feed and GTFS research

**Issue:** #1 — Document Renfe feed and GTFS samples  
**Research date:** 2026-12-10 (UTC)  
**Status:** Point-in-time inspection; no Android application code implemented.

This document records observations from the official Renfe open-data resources and the downloaded snapshots in [`fixtures/renfe`](fixtures/renfe). Renfe publishes these data under CC BY 4.0. The fixture files are source snapshots, not synthetic or hand-authored payloads. The live JSON feeds are captured as returned, and the two original static GTFS ZIP downloads are retained for reproducibility. Feed timestamps below can differ because each endpoint was fetched separately.

## Official resources inspected

| Data | Official resource | Format | Portal-stated refresh |
|---|---|---|---:|
| Cercanías positions | [vehicle_positions.json](https://gtfsrt.renfe.com/vehicle_positions.json) | GTFS-Realtime JSON | 20 s |
| Cercanías trip updates | [trip_updates.json](https://gtfsrt.renfe.com/trip_updates.json) | GTFS-Realtime JSON | 20 s |
| Cercanías alerts | [alerts.json](https://gtfsrt.renfe.com/alerts.json) | GTFS-Realtime JSON | 20 s |
| AV/LD/MD positions | [vehicle_positions_LD.json](https://gtfsrt.renfe.com/vehicle_positions_LD.json) | GTFS-Realtime JSON | 15 s |
| AV/LD/MD trip updates | [trip_updates_LD.json](https://gtfsrt.renfe.com/trip_updates_LD.json) | GTFS-Realtime JSON | 30 s |
| Cercanías/Rodalies static schedule | [fomento_transit.zip](https://ssl.renfe.com/ftransit/Fichero_CER_FOMENTO/fomento_transit.zip) | GTFS ZIP | Portal shows last-updated date; no interval stated |
| AV/LD/MD static schedule | [google_transit.zip](https://ssl.renfe.com/gtransit/Fichero_AV_LD/google_transit.zip) | GTFS ZIP | Portal shows last-updated date; no interval stated |

The portal describes the AV/LD/MD position and trip-update feeds as covering Alta Velocidad, Larga Distancia, and Media Distancia. It describes the Cercanías feeds separately; the Cercanías alerts dataset includes accessibility, replacement bus, and infrastructure/service notices. The AV/LD/MD live-data listing inspected here has positions and trip updates, but no equivalent alerts dataset.

## Static GTFS archive inventory

Both ZIPs passed archive listing and were parsed to count rows and inspect headers. Counts below are snapshot-specific.

| File | GTFS tables observed | Snapshot rows |
|---|---|---|
| `fomento_transit.zip` | `agency.txt`, `calendar.txt`, `routes.txt`, `shapes.txt`, `stops.txt`, `stop_times.txt`, `transfers.txt`, `trips.txt` | 134,675 trips; 1,153 stops; 287 routes; 1,839,820 stop times; 450 calendar rows; 123,734 shapes |
| `google_transit.zip` | `agency.txt`, `calendar.txt`, `calendar_dates.txt`, `routes.txt`, `stops.txt`, `stop_times.txt`, `trips.txt` | 7,218 trips; 1,006 stops; 683 routes; 64,459 stop times; 7,218 calendar rows; 17,914 calendar-date exceptions |

The Cercanías snapshot has a `shapes.txt`; the AV/LD/MD snapshot inspected did not. Do not rely on AV/LD/MD route geometry being available from this GTFS archive. The two feeds have materially different table coverage and column schemas. For example, AV/LD/MD `stops.txt` includes `stop_code`, `location_type`, and `parent_station`; the observed Cercanías `stops.txt` has only five columns. The observed `trips.txt` columns also differ. Parsers must inspect headers and not assume identical service-family schemas.

The static archive URLs and contents can change. The portal does not state a fixed schedule ZIP refresh cadence. The checked-in ZIPs are the exact snapshots inspected for this issue, not a policy to bundle future production feed downloads into the app.

## Live payload structures observed

All sampled live JSON documents use a top-level `header` and `entity` array. The header included `gtfsRealtimeVersion: "2.0"` and a string `timestamp` in Unix seconds.

### Vehicle positions

Observed nested fields include:

```text
entity[].id
entity[].vehicle.trip.tripId
entity[].vehicle.position.latitude
entity[].vehicle.position.longitude
entity[].vehicle.currentStatus
entity[].vehicle.timestamp
entity[].vehicle.stopId
entity[].vehicle.vehicle.id
entity[].vehicle.vehicle.label
```

These are observed paths, not required-field guarantees. In the captured Cercanías sample, 4 of 342 records lacked latitude and longitude; all had a trip ID, status, stop ID, vehicle ID, label, and position timestamp. In the AV/LD/MD sample, all 177 records had coordinates, trip IDs, vehicle IDs, labels, and status. 29 lacked `stopId`, and all 177 lacked a per-vehicle `timestamp`. The feed header timestamp is therefore not interchangeable with a per-vehicle position time.

Observed `currentStatus` values were `IN_TRANSIT_TO`, `INCOMING_AT`, and `STOPPED_AT` in Cercanías; AV/LD/MD had `IN_TRANSIT_TO` and `STOPPED_AT` in this sample.

### Trip updates

Observed paths include `entity[].id`, `entity[].tripUpdate.trip.tripId`, `scheduleRelationship`, optional trip-level `delay`, `stopTimeUpdate[]`, stop IDs, and arrival time/delay. The sampled Cercanías payload also included `tripUpdate.vehicle.wheelchairAccessible`; this did not appear in the sampled AV/LD/MD payload. Optional fields vary by record and service family.

### Alerts

The sampled alerts feed included `entity[].id`, `alert.activePeriod[]`, `alert.informedEntity[]`, and `alert.descriptionText.translation[]` with text and language. One inspected example described an elevator outage. This documents only the captured alert shape; it does not claim every alert has those fields.

## Snapshot counts, identities, and duplicate behavior

| Live file | Entities | Unique entity IDs | Duplicate entity IDs | Other identity observation |
|---|---:|---:|---:|---|
| `vehicle_positions.json` | 342 | 342 | 0 | 342 trip IDs; 342 vehicle records but 341 distinct vehicle IDs |
| `vehicle_positions_LD.json` | 177 | 128 | 29 IDs repeated | 176 distinct trip IDs; 128 distinct vehicle IDs |
| `trip_updates.json` | 348 | 348 | 0 | 348 distinct trip IDs |
| `trip_updates_LD.json` | 199 | 197 | 2 IDs repeated | 197 distinct trip IDs |

In the AV/LD/MD position sample, repeated entity IDs included `VP_00621` (5 records), and there were 29 vehicle IDs represented more than once. Entity ID and vehicle ID therefore cannot safely key a map entry alone. The existence of repeated IDs does **not** establish why Renfe emits those records; whether they are alternate scheduled trip variants, data duplication, or another operational convention needs validation.

Initial identity guidance for implementation:

- Namespace every candidate by service family/source.
- Preserve entity ID, vehicle ID, label, and trip ID as separate source attributes.
- Do not assume GTFS-Realtime entity IDs are unique. For the inspected AV/LD/MD position feed, they are not.
- Candidate app identity should prefer service family + normalized vehicle ID, with service family + trip ID as fallback; keep an identity-confidence marker.
- Do not merge separate trip IDs solely because vehicle ID/position matches. First validate whether a repeated vehicle/trip combination reflects an actual duplicate or a distinct operating record.
- Within identical service-family + trip ID records, deduplicate only with a documented precedence rule using position timestamp when present, then source header/fetch timestamp. Since AV/LD/MD samples had no per-vehicle timestamp, do not imply its point has an individual timestamp.

These are safe design proposals based on the observed data, not a claim that Renfe guarantees vehicle ID stability or cross-day uniqueness.

## Live-to-static joins

The current-day live IDs were checked against the `trip_id` and `stop_id` sets in the corresponding downloaded static ZIP. This is a literal ID join, not a semantic match or a proof that the static trip is active today.

| Live source | Trip ID references matching static `trips.txt` | Stop ID references matching static `stops.txt` |
|---|---:|---:|
| Cercanías positions | 288 / 342 | 339 / 342 |
| AV/LD/MD positions | 175 / 177 | 148 / 148 provided stop IDs (29 records had no stop ID) |
| Cercanías trip updates | 292 / 348 | 343 / 343 stop references |
| AV/LD/MD trip updates | 197 / 199 | 183 / 183 stop references |

Unmatched live trip IDs could reflect feed/static version or service-date differences, archive contents, or other data issues; this inspection does not establish the cause. Keep unmatched live trains visible with whatever basic feed information exists. Stop joins were strong for references that were present, but a missing `stopId` still prevents stop matching.

## Data quality notes

- The Cercanías position snapshot had four records with missing coordinates. A map renderer must omit the marker or represent the record outside the geographic layer; it must not invent coordinates.
- The AV/LD/MD position snapshot had 29 missing stop IDs and no per-vehicle timestamps. A display can show position and feed freshness, but cannot honestly show a per-vehicle reported-at time for those records.
- Repeated AV/LD/MD position entity IDs and vehicle IDs require explicit deduplication and identity handling.
- Trip-update feeds also had duplicate entity/trip IDs in the AV/LD/MD snapshot (199 entities, 197 unique entity IDs and trip IDs).
- Static schemas differ between the two service families, and the AV/LD/MD archive lacked the `shapes.txt` present in the Cercanías archive.
- Sample headers were not synchronized. The Cercanías position and trip-update feeds had header timestamps around 20:49 UTC; the AV/LD/MD position feed header was around 19:49 UTC, while AV/LD/MD trip updates were around 20:49 UTC. This is a stale-looking point-in-time discrepancy of about one hour for the AV/LD/MD positions snapshot, not evidence of a stable outage or an explanation for it. The published polling interval alone does not ensure every response is fresh.
- The live feeds are snapshots, not query APIs: no filter/search parameters were observed in the official resource URLs.

## Fixture inventory

| Fixture | Purpose |
|---|---|
| `fixtures/renfe/vehicle_positions.json` | Complete Cercanías positions response captured for this research |
| `fixtures/renfe/vehicle_positions_LD.json` | Complete AV/LD/MD positions response; includes repeated IDs observed above |
| `fixtures/renfe/trip_updates.json` | Complete Cercanías trip-updates response |
| `fixtures/renfe/trip_updates_LD.json` | Complete AV/LD/MD trip-updates response; includes repeated IDs observed above |
| `fixtures/renfe/alerts.json` | Complete Cercanías alerts response |
| `fixtures/renfe/fomento_transit.zip` | Static Cercanías/Rodalies GTFS archive inspected above |
| `fixtures/renfe/google_transit.zip` | Static AV/LD/MD GTFS archive inspected above |

Keep these fixtures immutable as source snapshots. Parser unit tests should select records from them or use small derived test cases that retain source provenance; do not rewrite the downloaded feed into a different schema and label it as an official response.

## Confirmed behavior vs. assumptions to validate

**Confirmed for the inspected portal/snapshots:** official source URLs, resource formats, portal-stated refresh intervals, CC BY 4.0 dataset license, observed fields and missing values, archive table inventories, and literal ID-join counts above.

**Still to validate during implementation:**

1. Whether vehicle IDs remain stable for a train across trips and service days, and whether their namespace is only service-family-specific.
2. Why the AV/LD/MD feed emits repeated entity IDs/vehicle IDs and which records, if any, should be combined.
3. Why some live trip IDs did not join to the downloaded static trip tables.
4. Why one sampled AV/LD/MD positions header timestamp was roughly an hour older than the other current feed headers.
5. Whether static ZIP table schemas and ID formats remain consistent across later downloads, and how frequently Renfe republishes them.
6. Whether the position JSON endpoints always include the same optional paths and how to distinguish a true zero coordinate from absent/null coordinates.
7. Observed feed publication latency over multiple samples; portal refresh intervals are not a per-vehicle freshness or availability SLA.

## Source and attribution

Source: Renfe Data, [data.renfe.com](https://data.renfe.com/), CC BY 4.0. The official portal attributes its open datasets to Renfe and links to the relevant licensing terms. Retain source attribution in the app and in derived-data documentation.
