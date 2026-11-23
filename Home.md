AntiHunter is detection firmware for the DIGI node, an ESP32 board with a LoRa radio. A node listens to the Wi-Fi and Bluetooth around it and watches its own vibration sensor. It tells you about devices that are new or do not belong, and about attacks on a Wi-Fi network, and it logs what it hears to an SD card. You place nodes around an area. Each node sends its alerts by LoRa radio to your other nodes and your phone. A node needs no internet connection. It runs from two 18650 cells through its power board, which gives the regulated 5 V the board needs.

The Start pages, in order, take you from choosing hardware to a working node. Each feature page covers what the feature does, how to start it, its settings, and fixes. The field exercises in the sidebar walk a team through real scenarios, inject by inject.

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
| [DIGI C5](DIGI-C5) | ESP32-C5 | Wi-Fi on 2.4 and 5 GHz, Bluetooth on 2.4 GHz | Testing |
| [RadarNode](RadarNode) | ESP32-C5 | 24 GHz radar, then a Wi-Fi and Bluetooth sweep | Experimental |
| SDR node | ESP32-S3 | Wideband radio capture | In development |

## How the pieces fit together

You control a node in any of these ways:

- **Web UI** — a web page the node serves on its own Wi-Fi access point. Full builds only.
- **Mesh commands** — text messages sent from any Meshtastic radio on the node's channel. Full and Headless builds.
- **USB serial** — a serial monitor at 115200 baud.
- **Command Center** — a server that draws a whole fleet of nodes on one map and automates their scans. See the [Command Center repository](https://github.com/TheRealSirHaXalot/AntiHunter-Command-Control-PRO).

One node works on its own. Several nodes on the same mesh share scans and, with GPS, triangulate a device's position. See [Fleet management](Fleet-management).

## What it detects

### Find devices

| Feature | What it does |
|---|---|
| [Target scan](Target-scan) | Alerts when it hears a MAC, vendor, or network name on your watchlist. |
| [Device discovery](Device-discovery) | Lists nearby Wi-Fi access points and Bluetooth devices. |
| [Device classifier](Device-classifier) | Reads each Bluetooth advertisement and labels the device, such as AirPods, a Tile tag, a drone, or a tire-pressure sensor. |
| [Probe requests](Probe-requests) | Shows which network names each phone or laptop is looking for. |
| [Randomized MAC tracer](Randomized-MAC-tracer) | Links a phone's changing MAC addresses back to one device. |
| [Drone Remote ID](Drone-Remote-ID) | Reads a drone's ID, position, flight data, and the operator's location. |
| [Triangulation](Triangulation) | Three or more nodes with GPS estimate where a device is. |

### Watch an area

| Feature | What it does |
|---|---|
| [Baseline anomaly](Baseline-anomaly) | Learns which devices belong, then reports new, missing, returning, and moving ones. |
| [CSI motion](CSI-motion) (Beta) | Detects people moving nearby, even through walls, from changes in Wi-Fi signals. |
| [Vibration and tamper](Vibration-and-tamper) | When the node is moved, it alerts you and can start a scan or packet capture on its own. |

### Detect attacks

| Feature | What it does |
|---|---|
| [Sentinel](Sentinel) | Reports Wi-Fi attacks in the background, such as deauth floods, evil twins, and handshake capture. It names the attack tool when it recognizes one. |
| [Deauth detection](Deauth-detection) | Logs every deauth frame and flags floods. |

### Capture and respond

| Feature | What it does |
|---|---|
| [Packet capture](Packet-capture) | Saves Wi-Fi or Bluetooth traffic to SD as a file Wireshark opens. |
| [Attack response](Attack-response) | Starts a triangulation, a capture, or a scan when Sentinel confirms an attack. Off until you turn it on. |
| [Scheduled scans](Scheduled-scans) | Runs a scan at a set time, once or every day. |
| [Campaigns](Campaigns) | Tags every log line with a campaign name between a start and a stop. |
| [Secure wipe](Secure-wipe) | Erases the node's data on command, or on its own if someone tampers with it. |

## Field exercises

Tabletop scenarios for a team, each with injects and a debrief.

- [Vehicle tripwire](How-to-leave-a-node-in-a-vehicle)
- [Locate a device](How-to-locate-a-device)
- [Overnight watch](How-to-watch-a-site-overnight)
- [Drone overwatch](How-to-watch-for-drones)
- [Defend your Wi-Fi](How-to-protect-your-wifi)
- [Multi-node perimeter](How-to-run-several-nodes)
- [Alerts on your phone](How-to-get-alerts-on-your-phone)

## Reference

- [Mesh commands](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md)
- [HTTP API](https://github.com/lukeswitz/AntiHunter/blob/main/docs/api-reference.md)
- [Settings](Settings)
- [Troubleshooting](Troubleshooting)
- [Build from source](Build-from-source)
- [Operator's Guide (PDF)](https://github.com/lukeswitz/AntiHunter/blob/main/docs/AntiHunter-Operators-Guide.pdf)
- [Assembly Manual (PDF)](https://github.com/lukeswitz/AntiHunter/blob/main/hw/Prototype_STL_Files/Antihunter-DIGINODE-AssemblyManual.pdf)

## Beta and experimental features

Features labeled **(Beta)** run only in the Beta firmware. Features labeled **(experimental)** may give wrong results.
