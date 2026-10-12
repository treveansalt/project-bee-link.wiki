# Logging and backups

## Three different storage roles

| Storage | Role | Current status |
| --- | --- | --- |
| Bike microSD | Primary capture while riding away from Wi-Fi | Planned firmware |
| Local SQLite | Secondary archive of accepted raw and decoded captures | Implemented |
| Home Assistant | Selected fresh sensors, automations and recorder history | Optional bridge; real integration needs testing |

Browser demo recordings are separate from these stores. The receiver continues accepting and storing uploads while the dashboard is closed, as long as the receiver process remains running.

## Upload a capture file

From `app`, upload a real producer-generated capture:

```sh
python tools/upload_capture.py capture.jsonl
```

For another receiver, add `--logger http://<logger-ip>:8765`. Set `BEELINK_TOKEN` in the process environment when authentication is enabled. The uploader defaults to batches of 50 samples and never deletes the original file.

Identical retries are safe. A sample is identified by device ID, capture ID and sequence. Reusing that identity with changed contents rejects the entire batch. Advance upload progress only after matching committed acknowledgements.

Keep a unique capture ID for every sequence namespace. Do not reset the sequence while reusing the same capture ID. Synthetic demo captures are rejected by the real receiver.

## Capacity and retention

The default archive is `app/data/bee-link.sqlite`, using SQLite WAL mode. A custom location can be selected with `server.py --db <path>`. There is no automatic archive purge or retention policy.

Monitor growth before choosing an SD card or disk. As an illustration, 100 frames per second at 200–400 serialized bytes per frame is roughly 1.7–3.5 GB per day before database overhead. This is not a measured Ultra Bee traffic rate or a demonstrated throughput limit.

## Back up and restore

For a simple complete archive backup, stop the receiver cleanly, then copy the database directory, configuration and any original captures to separate storage. An application-aware live backup can use SQLite’s online backup API.

Do not copy only the main database file during active WAL writes: recent data can be in the companion WAL file. JSONL export is portable but is not a complete SQLite backup; receipt times and submitted originals are also stored in the database.

To restore, stop the receiver, preserve the existing directory, put the backed-up database at the configured path and restart with the same configuration. Check sample counts and replay a known capture. Restoration has not yet been exercised as an automated end-to-end recovery test.

Keep microSD originals independently until a deliberate retention policy has been validated.