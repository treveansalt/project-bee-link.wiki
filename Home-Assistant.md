# Home Assistant integration

Bee Link has an optional MQTT sensor bridge. It publishes eligible fresh telemetry to Home Assistant without requiring a vendor account. A working MQTT broker and Home Assistant MQTT integration are prerequisites.

## Start the bridge

Inside `app`:

```sh
python -m pip install -r requirements-mqtt.txt
python mqtt_bridge.py --broker <broker-ip>
```

Set `MQTT_USERNAME` and `MQTT_PASSWORD` in the process environment when required by the broker. Set `BEELINK_TOKEN` if the receiver requires authentication. Use `python3` on systems where that is the Python command.

Useful options:

| Option | Purpose |
| --- | --- |
| `--logger http://<logger-ip>:8765` | Connect to a receiver on another machine |
| `--device ultra-bee` | Select the capture device ID |
| `--tls --port 8883` | Use validated TLS with a correctly configured broker |
| `--gps` | Opt in to publishing location to your private broker |
| `--include-provisional` | Include provisional fields during decoding work |

Do not put credentials in source files, Git or screenshots.

## What appears in Home Assistant

By default, only metadata-known signals labelled `verified` and no older than ten seconds are published. Location fields are excluded unless `--gps` is supplied. No eligible readings means no new sensors; simulation does not supply live bike data.

The bridge uses MQTT v5, publishes states at most once a second and sets a 15-second sensor expiry. Discovery and process availability are retained; readings are not retained. Discovery is reannounced after reconnect or Home Assistant’s default birth message.

The bridge provides sensors, not bike controls. Its confidence and evidence attributes should remain visible when evaluating provisional signals.

## History and automations

Old SD uploads are archived by Bee Link but are not replayed as current Home Assistant states. Home Assistant does not backdate recorder history to match uploaded bike timestamps. Use Bee Link replay and exports for complete historical captures.

Possible future automations include storage reminders, low reported charge alerts and unusual verified temperature trends. Add availability checks and sensible delays; missing telemetry must not be treated as zero.

The bridge’s discovery and freshness rules are covered by automated tests. Live broker authentication, reconnect behaviour and Home Assistant ingestion still need validation on your installation.

[Troubleshooting](https://github.com/treveansalt/project-bee-link/wiki/Troubleshooting) covers missing sensors and stale readings.