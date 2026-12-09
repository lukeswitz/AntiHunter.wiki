AntiHunter is detection firmware for the DIGI node, an ESP32 board with a LoRa radio. A node listens to the Wi-Fi and Bluetooth around it and watches its own vibration sensor. It tells you about devices that are new or do not belong, and about attacks on a Wi-Fi network, and it logs what it hears to an SD card. You place nodes around an area. Each node sends its alerts by LoRa radio to your other nodes and your phone. A node needs no internet connection. It runs from two 18650 cells through its power board, which gives the regulated 5 V the board needs.

## How to read this wiki

The wiki is one path, from choosing a node to running a fleet of them. The first time through, read the parts in order. Each page ends with a link to the next page and a sentence on why it comes next. Later, use the sidebar to go straight to the page you need.

| Part | What you do in it | First page |
|---|---|---|
| 1. Hardware | Buy or build a node, power it, and learn which board you have | [Choose your hardware](Choose-your-hardware) |
| 2. Installation | Pick a build, flash it, set up the LoRa radio, and change the published defaults | [Full or Headless](Full-or-Headless) |
| 3. Controls | Use the web UI, USB serial and mesh commands, and set the options every scan uses | [Web UI tour](Web-UI-tour) |
| 4. Device detection | List what the node hears, alert on the devices you care about, and read drone broadcasts | [Device discovery](Device-discovery) |
| 5. Area monitoring | Learn which devices belong, report what changes, and know when the node is moved | [Baseline anomaly](Baseline-anomaly) |
| 6. Attack detection | Spot attacks on Wi-Fi networks, record the traffic, and start a response on its own | [Sentinel](Sentinel) |
| 7. Unattended operation | Schedule scans, keep the clock right, and save battery | [Scheduled scans](Scheduled-scans) |
| 8. Data | Read, export, tag, protect and erase what the node logged | [Data explorer](Data-explorer) |
| 9. Multiple nodes | Command a fleet on one channel, locate a device, and see every node on one map | [Fleet management](Fleet-management) |
| 10. Field exercises | Practice real scenarios with a team, from one node up to a fleet | [Field exercises](Field-exercises) |
| 11. Help | Fix the usual problems, or build the firmware yourself | [Troubleshooting](Troubleshooting) |

## Node types

| Node | Board | Covers | Status |
|---|---|---|---|
| [DIGI](DIGI-node) | ESP32-S3 | Wi-Fi and Bluetooth, 2.4 GHz | Stable |
| [DIGI C5](DIGI-C5) | ESP32-C5 | Wi-Fi on 2.4 and 5 GHz, Bluetooth on 2.4 GHz | Stable and Beta |
| [RadarNode](RadarNode) | ESP32-C5 | 24 GHz radar, then a Wi-Fi and Bluetooth sweep | Experimental |
| SDR node | ESP32-S3 | Wideband radio capture | In development |

## How you control a node

You control a node in any of these ways. Part 3 covers the first three, and part 9 covers the Command Center.

- **Web UI**: the node serves a web page on its own Wi-Fi access point. Only Full builds have it.
- **Mesh commands**: you send text messages from any Meshtastic radio on the node's channel. Full and Headless builds take them.
- **USB serial**: you open a serial monitor at 115200 baud on the USB port.
- **Command Center**: a server draws a whole fleet of nodes on one map and automates their scans. It works with Full and Headless builds.

One node works on its own. Several nodes on the same mesh share scans and, with GPS, triangulate a device's position.

## Reference documents

- [Mesh commands](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md)
- [HTTP API](https://github.com/lukeswitz/AntiHunter/blob/main/docs/api-reference.md)
- [Operator's Guide (PDF)](https://github.com/lukeswitz/AntiHunter/blob/main/docs/AntiHunter-Operators-Guide.pdf)
- [Assembly Manual (PDF)](https://github.com/lukeswitz/AntiHunter/blob/main/hw/Prototype_STL_Files/Antihunter-DIGINODE-AssemblyManual.pdf)

## Beta and experimental features

Features labeled **(Beta)** run only in the Beta firmware. Features labeled **(experimental)** may give wrong results.

---

Part 1 starts with the hardware AntiHunter runs on.

Next: [Choose your hardware](Choose-your-hardware) →
