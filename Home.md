AntiHunter is a perimeter defense platform built from nodes. A **node** is an ESP32 board with a Meshtastic LoRa radio, running AntiHunter firmware. You place nodes around an area. Each node watches Wi-Fi, Bluetooth, and its own vibration sensor, reports what it finds over the LoRa radio mesh, and logs everything to an SD card. A node needs no internet and runs on battery.

The Start pages, in order, take you from choosing hardware to a working node. Each feature page covers what the feature does, how to start it, its settings, and fixes.

## Where to start

1. [Choose your hardware](Choose-your-hardware) — buy a node, or pick the parts to build one.
2. [Full or Headless](Full-or-Headless) — pick the build to flash.
3. [Flash a node](Flash-a-node) — from your browser, with no tools to install.
4. [Meshtastic radio setup](Meshtastic-radio-setup) — set the LoRa region, or the radio never transmits.
5. [First setup](First-setup) — change the default passwords and keys before you deploy.

## Node types

| Node | Board | Covers | Status |
|---|---|---|---|
| [DIGI](DIGI-node) | ESP32-S3 | Wi-Fi and Bluetooth, 2.4 GHz | Stable |
| [DIGI C5](DIGI-C5) | ESP32-C5 | Wi-Fi and Bluetooth, 2.4 and 5 GHz | Testing |
| [RadarNode](RadarNode) | ESP32-C5 | 24 GHz radar, then a Wi-Fi and Bluetooth sweep | Experimental |
| SDR node | ESP32-S3 | Wideband radio capture | In development |

## How the pieces fit together

You control a node in any of these ways:

- **Web UI** — a web page the node serves on its own Wi-Fi access point. Full builds only.
- **Mesh commands** — text messages sent from any Meshtastic radio on the node's channel. Full and Headless builds.
- **USB serial** — a serial monitor at 115200 baud.
- **Command Center** — a server that draws a whole fleet of nodes on one map and automates their scans. See the [Command Center repository](https://github.com/TheRealSirHaXalot/AntiHunter-Command-Control-PRO).

One node works on its own. Several nodes on the same mesh share scans and, with GPS, triangulate a device's position.

## What it detects

**Find devices:** [target scan](Target-scan), [device discovery](Device-discovery), [device classifier](Device-classifier), [probe requests](Probe-requests), [randomized MAC tracer](Randomized-MAC-tracer), [drone Remote ID](Drone-Remote-ID), [triangulation](Triangulation).

**Watch an area:** [baseline anomaly](Baseline-anomaly), [CSI motion](CSI-motion), [vibration and tamper](Vibration-and-tamper).

**Detect attacks:** [Sentinel](Sentinel), [deauth detection](Deauth-detection).

**Capture and respond:** [packet capture](Packet-capture), [attack response](Attack-response), [scheduled scans](Scheduled-scans), [campaigns](Campaigns), [secure wipe](Secure-wipe).

## Beta and experimental features

Features labeled **(Beta)** run only in the Beta firmware. Features labeled **(experimental)** may give wrong results.
