AntiHunter runs on a node, a small board with Wi-Fi, Bluetooth and a LoRa radio. You can buy a node ready to run, buy a kit or a bare board and assemble it, or build one from parts. Whichever you pick, AntiHunter is not on it yet. You flash it yourself in part 2.

## Boards

Use the [DIGI node](DIGI-node) (ESP32-S3) for the stable 2.4 GHz build. Add a [DIGI C5](DIGI-C5) to your fleet to watch 5 GHz Wi-Fi as well as 2.4 GHz. It runs every DIGI feature on the same PCB. The [RadarNode](RadarNode) adds a 24 GHz radar.

## Store tiers

The [store](https://lectronz.com/stores/antihunter) sells the DIGI node at four tiers. The last column links each tier's setup note and the build documents it needs.

| Tier | What's included | What you supply | Documents |
|---|---|---|---|
| **1. Assembled** | Built and tested, with card, Wi-Fi, LoRa and GPS antennas, and Meshtastic flashed on the radio | Two 18650 cells | [Tier 1 note](https://github.com/lukeswitz/AntiHunter/blob/main/docs/note-tier1-assembled.pdf) |
| **2. Parts Kit** | Every part loose, with the printed case and a passive GPS antenna | Assembly, soldering tools, radio setup, two 18650 cells, an active GPS antenna | [Tier 2 note](https://github.com/lukeswitz/AntiHunter/blob/main/docs/note-tier2-parts-kit.pdf), [assembly manual](https://github.com/lukeswitz/AntiHunter/blob/main/hw/Prototype_STL_Files/Antihunter-DIGINODE-AssemblyManual.pdf) |
| **3. Soldered Core PCB** | Board with all parts soldered, 8 GB card, Meshtastic flashed on the radio, Wi-Fi, LoRa and GPS antennas | Regulated 5 V power, optional enclosure | [Tier 3 note](https://github.com/lukeswitz/AntiHunter/blob/main/docs/note-tier3-populated-pcb.pdf) |
| **4. Bare PCB** | One empty board | All parts, soldering, radio setup, a [FAT32](Hardware-and-BOM) SD card | [Tier 4 note](https://github.com/lukeswitz/AntiHunter/blob/main/docs/note-tier4-bare-pcb.pdf), [bill of materials](https://github.com/lukeswitz/AntiHunter/blob/main/hw/Prototype_STL_Files/BOM-Links.md), [enclosure files](https://github.com/lukeswitz/AntiHunter/tree/main/hw/Prototype_STL_Files), [assembly manual](https://github.com/lukeswitz/AntiHunter/blob/main/hw/Prototype_STL_Files/Antihunter-DIGINODE-AssemblyManual.pdf) |

On every tier you still set the radio's LoRa region and your own channel. A new radio has no region and cannot transmit. See [Meshtastic radio setup](Meshtastic-radio-setup).

## Build from parts

The core of a node is:

- A **Seeed XIAO ESP32-S3** (8 MB flash or more), or a **XIAO ESP32-C5** for 2.4 and 5 GHz
- A **Meshtastic board**: Heltec V3.2 (recommended) or T114
- A **GPS module, SD card, vibration sensor, and real-time clock**

The full parts list, the pinout, and the enclosure files are on [Hardware and BOM](Hardware-and-BOM). To build a node without a store tier, buy the parts from the [bill of materials](https://github.com/lukeswitz/AntiHunter/blob/main/hw/Prototype_STL_Files/BOM-Links.md), print the [enclosure files](https://github.com/lukeswitz/AntiHunter/tree/main/hw/Prototype_STL_Files), and follow the [assembly manual](https://github.com/lukeswitz/AntiHunter/blob/main/hw/Prototype_STL_Files/Antihunter-DIGINODE-AssemblyManual.pdf).

> [!IMPORTANT]
> Use a regulated 5 V supply. Unregulated batteries cause voltage instability. See [Hardware and BOM](Hardware-and-BOM).

---

The next page lists every part of a node and how to power it. Read its power and antenna sections even if you bought a finished node.

← [Home](Home) | **Part 1: Hardware** | [Hardware and BOM](Hardware-and-BOM) →
