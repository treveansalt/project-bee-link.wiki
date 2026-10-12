# Using the dashboard

## Understand the operating mode

| Mode | What the readings mean |
| --- | --- |
| Simulation | Synthetic values for exploring the interface without a bike |
| Live receiver | The latest uploaded readings, with capture-time freshness |
| Replay | Historical readings from an imported or recorded capture |

Do not interpret simulation as an actual battery measurement. Uploading an old ride does not make its readings current. Missing and stale values remain visibly missing or stale rather than becoming zero.

## Views and readings

The dashboard includes battery detail, temperatures, speed, GPS route sketches, logging and signal evidence. Actual availability depends on what a future validated producer supplies. Cell-group counts come from the data stream; demo groups are synthetic.

Evidence includes capture time, source, decoder version and confidence. A producer-supplied `verified` label is an assertion, not independent certification by the dashboard. Reported state of charge is not a battery health measurement.

## Saved capture overview

When connected to the receiver, **Rides & logs** shows up to 50 recent captures for the selected device. It displays capture ID, start and end times, elapsed span, sample count and missing sequence numbers.

Refresh manually, or let uploads refresh the overview at most once every 15 seconds. The overview uses stored captures, including samples outside the history currently loaded in the browser.

The span includes stops and gaps; it is not moving time. Missing sequence numbers count holes within the observed range and do not prove lost CAN frames.

## Record, replay and export

In simulation, record a demo, stop it, replay it and export it. Browser demo storage is limited to three recordings with 2,000 samples each. Export important captures; browser data can be cleared, and active recording is not crash-proof.

Importing JSONL or JSON into the browser is replay only: it does not add records to SQLite. JSONL exports preserve raw frames and decoded readings. CSV exports contain decoded numeric readings and their metadata, rather than raw CAN frames.

GPS routes are local sketches without internet map tiles. Route lines break across gaps over ten seconds. Distance estimates from speed samples are incomplete when coverage has gaps.

[Logging and backups](https://github.com/treveansalt/project-bee-link/wiki/Logging-and-Backups) explains durable storage and uploads.