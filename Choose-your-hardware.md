AntiHunter runs on a node, a small board with Wi-Fi, Bluetooth and a LoRa radio. You can buy a node ready to run, buy a kit or a bare board and assemble it, or build one from parts. Whichever you pick, AntiHunter is not on it yet. You flash it yourself in part 2.

## Buy a node

The [store](https://lectronz.com/stores/antihunter) sells nodes at four tiers.

| Tier | What's included | What you supply |
|---|---|---|
| **Bare PCB** ([note](https://github.com/lukeswitz/AntiHunter/blob/main/docs/note-tier4-bare-pcb.pdf)) | One empty board | All parts, soldering, radio setup, a [FAT32](Hardware-and-BOM) SD card |
| **Soldered Core PCB** ([note](https://github.com/lukeswitz/AntiHunter/blob/main/docs/note-tier3-populated-pcb.pdf)) | Board with all parts soldered, 8 GB card, Meshtastic flashed on the radio, Wi-Fi, LoRa and GPS antennas | Regulated 5 V power, optional enclosure |
| **Parts Kit** ([note](https://github.com/lukeswitz/AntiHunter/blob/main/docs/note-tier2-parts-kit.pdf)) | Every part loose, except the GPS antenna and batteries | Assembly, radio setup, two 18650 cells, GPS antenna |
| **Assembled** ([note](https://github.com/lukeswitz/AntiHunter/blob/main/docs/note-tier1-assembled.pdf)) | Built and tested, with card, GPS antenna, and Meshtastic flashed on the radio | Two 18650 cells |

On every tier you still set the radio's LoRa region and your own channel. A new radio has no region and cannot transmit. See [Meshtastic radio setup](Meshtastic-radio-setup).

## Build from parts

The core of a node is:

- A **Seeed XIAO ESP32-S3** (8 MB flash or more), or a **XIAO ESP32-C5** for 2.4 and 5 GHz
- A **Meshtastic board**: Heltec V3.2 (recommended) or T114
- A **GPS module, SD card, vibration sensor, and real-time clock**

The full parts list, the pinout, and the enclosure files are on [Hardware and BOM](Hardware-and-BOM).

> [!IMPORTANT]
> Use a regulated 5 V supply. Unregulated batteries cause voltage instability. See [Hardware and BOM](Hardware-and-BOM).

## Which board

Use the [DIGI node](DIGI-node) (ESP32-S3) for the stable 2.4 GHz build. Use the [DIGI C5](DIGI-C5) for 2.4 and 5 GHz, which is in testing. The [RadarNode](RadarNode) adds a 24 GHz radar.

---

The next page lists every part of a node and how to power it. Read its power and antenna sections even if you bought a finished node.

← [Home](Home) | **Part 1: Hardware** | [Hardware and BOM](Hardware-and-BOM) →
