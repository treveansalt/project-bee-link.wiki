# Hardware and roadmap

## What exists now

The browser dashboard, local receiver, SQLite archive, capture overview, upload utility and optional MQTT sensor bridge are implemented. The software has a simulated mode and 18 passing automated tests.

**ESP32 capture firmware is not implemented or flashed.** No Ultra Bee CAN mapping, connector pinout, bitrate, GPS hardware or power arrangement has been validated by this project. The software is not a complete on-bike installation kit.

## Intended gateway

The proposed gateway combines an appropriate ESP32 variant, a protected external classical CAN transceiver, GPS, microSD and a protected power supply. An ESP32 CAN controller does not replace a physical transceiver.

Begin with verified listen-only operation, including suppression of transmitted frames, ACKs and active error signalling. Electrical behaviour during boot, reset, loss of power and wrong-bitrate conditions must be checked. Ordinary receive mode is not necessarily passive.

No connector or board wiring instructions are supplied until the exact specimen’s orientation, voltage domains, bus topology, grounds and existing termination are established.

## Development sequence

| Stage | Evidence required |
| --- | --- |
| Identify the specimen | Model, market, electronics revisions and redacted connector observations |
| Electrical survey | Protected reversible interface and measured silent operation |
| Baseline capture | Repeatable stationary observations, timestamps and loss/error counters |
| Decode | Variant-scoped definitions with reference measurements and replay fixtures |
| Firmware | Offline SD recording, reliable clock anchors and acknowledged uploads |
| Reproducible pilot | Power/sleep, restart, SD-full, power-loss and installation tests |

Preserve raw captures before promoting any signal meaning. Missing broadcasts on a sleeping bike do not justify guessed wake commands.

## Recording away from home

Firmware should append immutable captures to SD before upload, preserve original records and move an upload cursor only after committed acknowledgements. A boot UUID and monotonic clock are needed before a trustworthy UTC anchor exists; invented timestamps are unsuitable.

Switched power may miss parked charging data. Permanent power may drain the battery. Measure key-off consumption and unpowered-transceiver behaviour before permanent installation.

## Optional future integrations

BLE, an ESP32 local access point, phone relay, LoRaWAN, Meshtastic and MeshCore are possible research directions, not implemented features. Remote location reporting requires an appropriate transport and power design; GPS with home Wi-Fi alone is not an always-connected tracker.

[ESP32 implementation contract](https://github.com/treveansalt/project-bee-link/blob/main/app/docs/esp32.md) · [Phased research roadmap](https://github.com/treveansalt/project-bee-link/blob/main/docs/roadmap.md)