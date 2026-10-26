AntiHunter is a perimeter defense platform. You place small detection nodes around an area. Each node watches Wi-Fi, Bluetooth, and its own vibration sensor, reports what it finds over a LoRa radio mesh, and logs everything to an SD card. A node needs no internet and runs on battery.

This wiki breaks down every feature: what it does, how it works, how to start it from the web UI or over the mesh, its settings, and what to do when it misbehaves.

## How the pieces fit together

A **node** is an ESP32 board with a Meshtastic LoRa radio, running AntiHunter firmware. You control it in any of these ways:

- **Web UI** — a web page the node serves on its own Wi-Fi access point. Full builds only.
- **Mesh commands** — text messages sent from any Meshtastic radio on the node's channel. Full and Headless builds.
- **USB serial** — a serial monitor at 115200 baud.
- **Command Center** — a server that draws a whole fleet of nodes on one map and automates their scans. See the [Command Center repository](https://github.com/TheRealSirHaXalot/AntiHunter-Command-Control-PRO).

One node works on its own. Several nodes on the same mesh share scans and, with GPS, triangulate a device's position.

## Node types

| Node | Board | Covers | Status |
|---|---|---|---|
| [DIGI](DIGI-node) | ESP32-S3 | Wi-Fi and Bluetooth, 2.4 GHz | Stable |
| [DIGI C5](DIGI-C5) | ESP32-C5 | Wi-Fi and Bluetooth, 2.4 and 5 GHz | Testing |
| [RadarNode](RadarNode) | ESP32-C5 | 24 GHz radar, then a Wi-Fi and Bluetooth sweep | Experimental |
| SDR node | ESP32-S3 | Wideband radio capture | In development |

## Where to start

1. [Choose your hardware](Choose-your-hardware) — buy a node, or pick the parts to build one.
2. [Flash a node](Flash-a-node) — from your browser, with no tools to install.
3. [Meshtastic radio setup](Meshtastic-radio-setup) — set the LoRa region, or the radio never transmits.
4. [First setup](First-setup) — change the default passwords and keys before you deploy.

## What it detects

**Find devices:** [target scan](Target-scan), [device discovery](Device-discovery), [device classifier](Device-classifier), [probe requests](Probe-requests), [randomized MAC tracer](Randomized-MAC-tracer), [drone Remote ID](Drone-Remote-ID), [triangulation](Triangulation).

**Watch an area:** [baseline anomaly](Baseline-anomaly), [CSI motion](CSI-motion), [vibration and tamper](Vibration-and-tamper).

**Detect attacks:** [Sentinel](Sentinel), [deauth detection](Deauth-detection).

**Capture and respond:** [packet capture](Packet-capture), [attack response](Attack-response), [scheduled scans](Scheduled-scans), [campaigns](Campaigns), [secure wipe](Secure-wipe).

## Mark beta and experimental features

Features labeled **(Beta)** run only in the Beta firmware. Features labeled **(experimental)** may give wrong results. Both are noted on their pages.
