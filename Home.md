# Bee Link

Bee Link is an independent project for Surron Ultra Bee owners who want local telemetry, useful ride records and control over their own data. The repository contains a working web dashboard and telemetry receiver, alongside research for a future ESP32, GPS and microSD gateway.

**Current status: software prototype, updated 13 October 2026.** The receiver, simulated dashboard, capture overview and optional MQTT bridge are implemented. ESP32 capture firmware, electrical connections and Ultra Bee CAN definitions remain unvalidated. No vehicle-control endpoint is provided.

## Start here

| Guide | What you will learn |
| --- | --- |
| [Getting started](Getting-Started) | Download, preview, run locally and connect from a phone |
| [Using the dashboard](Using-the-Dashboard) | Simulation, live readings, saved captures, replay and exports |
| [Logging and backups](Logging-and-Backups) | Where data lives, upload retries, storage and recovery |
| [Home Assistant](Home-Assistant) | MQTT discovery, fresh readings and optional GPS publication |
| [Capture API](Capture-API) | Endpoints, authentication, sample identity and decoder limits |
| [Hardware and roadmap](Hardware-and-Roadmap) | What is planned and what must be verified on the bike |
| [Troubleshooting](Troubleshooting) | Missing readings, connection problems and rejected uploads |
| [Contributing](Contributing) | Tests, evidence, privacy and useful first contributions |

## How the parts fit together

```mermaid
flowchart LR
  Bike[Ultra Bee CAN] --> Gateway[Planned passive ESP32 gateway]
  GPS[GPS receiver] --> Gateway
  Gateway --> SD[Primary microSD capture]
  SD --> Receiver[Implemented local receiver and SQLite archive]
  Receiver --> Dashboard[Implemented browser dashboard]
  Receiver --> MQTT[Optional MQTT bridge]
  MQTT --> HA[Home Assistant]
```

On-bike storage is intended to preserve rides away from home Wi-Fi. The local receiver provides a secondary archive; Home Assistant receives selected fresh sensors, rather than a complete raw ride log.

## What you can try today

Download the repository and open `app/OPEN-BEE-LINK.html` for a simulated preview, or run `app/server.py` with Python 3.11 or later. No bike connection is needed for the demo. All 18 automated tests passed for the current software update; this does not establish hardware compatibility.

![Bee Link dashboard with simulated data](https://raw.githubusercontent.com/treveansalt/project-bee-link/main/app/preview.jpg)

## Project boundaries

The project targets the **Ultra Bee**. It supplies no verified universal pinout, CAN bitrate or signal map. It does not implement tuning, battery revival, protection bypasses or a complete T-box replacement. Keep original vehicle protections intact and verify a specimen-specific passive interface before connecting anything.

The code is public and contributions are welcome. A reuse licence has not yet been selected; do not assume public visibility grants an open-source licence.

[Repository](https://github.com/treveansalt/project-bee-link) · [Issues](https://github.com/treveansalt/project-bee-link/issues) · [Detailed validation](https://github.com/treveansalt/project-bee-link/blob/main/app/VALIDATION.md)