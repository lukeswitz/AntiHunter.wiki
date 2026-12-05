The DIGI C5 puts a XIAO ESP32-C5 on the same PCB in place of the XIAO ESP32-S3, with the same footprint, peripherals, and mesh. Its Wi-Fi covers 2.4 GHz and 5 GHz, and its Bluetooth covers 2.4 GHz. The S3 covers 2.4 GHz only. The C5 runs every DIGI feature, and this page covers the differences.

The S3 is the board we sell and support. It has two cores, and the C5 has one, so the S3 has more room to scan, detect, and run the mesh at the same time. The C5's extra band matters less than it sounds: Bluetooth runs only on 2.4 GHz, and most Wi-Fi devices a node sees use 2.4 GHz too.

> **Beta.** Builders who want to swap between the S3 and C5 can mount the XIAO on pin headers. The [socketed housings](https://github.com/lukeswitz/AntiHunter/tree/main/hw/Prototype_STL_Files) have the taller USB opening for that, and the [parts list](https://github.com/lukeswitz/AntiHunter/blob/main/hw/Prototype_STL_Files/BOM-Links.md) names the sockets. A C5 soldered straight into the PCB can go back to the stable S3 firmware only by desoldering it and fitting an ESP32-S3.

## Bands and channels

The node has one radio, so it works on one band at a time. The band setting decides which of your channels the node scans.

| Band | Setting | Scans |
|---|---|---|
| 2.4 GHz | `0` | Channels 1 to 14 |
| 5 GHz | `1` | Channels above 14 |
| Both | `2` (default) | Every channel on your list |

Change the band under System → Settings → **Scanning** → **Band**, or with `@<NODE> CONFIG_BAND:<0|1|2>`. Stop any running scan first. The node keeps the setting across reboots.

## Flashing

Flash from the **Stable** or **Beta** channel of the [Web Flasher](https://lukeswitz.github.io/AntiHunter/) with the **XIAO ESP32-C5 (single-core)** board, or build the `AntiHunter-c5-full` or `AntiHunter-c5-headless` environment from `main` or `beta`. See [Build from source](Build-from-source).

## Known limits

- 5 GHz is for scanning only. The node's own Wi-Fi access point stays on channel 6 (2.4 GHz).
- Changing the band applies a new Wi-Fi country setting, which can drop clients connected to the access point.
- [CSI motion](CSI-motion) on a C5 separates movement from background less cleanly than on an S3, and its trigger scale is different. Do not copy a trigger value between the two boards.

## Full reference

The pinout (pad-by-pad against the S3), the build details, and the chip-level notes are in [ESP32-C5.md](https://github.com/lukeswitz/AntiHunter/blob/main/docs/ESP32-C5.md) and [ESP32-C5-firmware-notes.md](https://github.com/lukeswitz/AntiHunter/blob/main/docs/ESP32-C5-firmware-notes.md).

---

The next page covers the RadarNode, a C5 board with a radar in place of the clock. If you do not have one, skip to [Full or Headless](Full-or-Headless).

← [DIGI node](DIGI-node) | **Part 1: Hardware** | [RadarNode](RadarNode) →
