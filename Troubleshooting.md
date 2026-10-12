# Troubleshooting

| Symptom | Check |
| --- | --- |
| Dashboard shows attractive readings without a bike | Check whether simulation is selected. Those values are synthetic. |
| Live readings are missing | Confirm the receiver is running and real samples exist for the selected device. There is no finished gateway firmware yet. |
| Phone cannot open the dashboard | Check LAN address, same reachable network, firewall and `--host 0.0.0.0`. A loopback bind accepts only local connections. |
| Receiver refuses LAN startup | Set a random `BEELINK_TOKEN` of at least 24 characters. |
| API returns 401 | Check the bearer token and its process environment. Do not add it to the URL. |
| Browser reports cross-origin failure | Open the dashboard served by the receiver instead of connecting through an unrelated hosted page. |
| Old upload remains stale | Freshness uses capture time. Historical rides are not live readings. |
| Upload is rejected | Check schema, timestamps, batch limits and identity conflicts. One invalid sample rejects the batch. |
| No Home Assistant sensors | Check MQTT connection, selected device, confidence and capture age. Default publication requires known, verified fields no older than ten seconds. |
| No GPS in Home Assistant | GPS publication requires deliberate `--gps` opt-in. Check for fresh valid fixes. |
| Capture count differs from visible history | The overview aggregates stored captures; the browser loads a bounded history window. |
| Sequence holes appear | They identify gaps inside an observed sequence range, not proven lost CAN frames. Check producer numbering and upload completeness. |

## Collect useful diagnostics

Keep the receiver’s terminal output, exact command and software revision. Note the device ID, mode, timestamp age and steps to reproduce. Redact tokens, broker passwords, serial numbers and locations before sharing.

For a software check, run from `app`:

```sh
python -m unittest discover -s tests -v
node --check dist/app.js
```

Node is needed only for the optional JavaScript syntax check, not for the receiver. The current automated suite contains 18 tests.

If the problem persists, [open an issue](https://github.com/treveansalt/project-bee-link/issues) with a minimal redacted example. Avoid posting a full personal ride archive.