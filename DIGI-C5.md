The DIGI C5 puts a XIAO ESP32-C5 on the same PCB in place of the XIAO ESP32-S3, with the same footprint, peripherals, and mesh. Its Wi-Fi covers 2.4 GHz and 5 GHz, and its Bluetooth covers 2.4 GHz. The S3 covers 2.4 GHz only. The C5 runs every DIGI feature, and this page covers the differences.

The S3 is the board we sell and support. It has two cores, and the C5 has one, so the S3 has more room to scan, detect, and run the mesh at the same time. Bluetooth runs only on 2.4 GHz, and most Wi-Fi devices a node sees use 2.4 GHz too, so an S3 sees most of what is around it.

The C5 makes an excellent addition to an S3 fleet. It sees 5 GHz Wi-Fi, which an S3 cannot, and it reports over the same mesh. A few C5 nodes among your S3 nodes cover both bands. Read the [known limits](#known-limits) before you deploy one.

> **Swapping boards.** Builders who want to swap between the S3 and C5 can mount the XIAO on pin headers. The [socketed housings](https://github.com/lukeswitz/AntiHunter/tree/main/hw/Prototype_STL_Files) have the taller USB opening for that, and the [parts list](https://github.com/lukeswitz/AntiHunter/blob/main/hw/Prototype_STL_Files/BOM-Links.md) names the sockets. A C5 soldered straight into the PCB can go back to the S3 firmware only by desoldering it and fitting an ESP32-S3.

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
- The C5 has one core, so a scan, detection and the mesh share it. An S3 has two.
- The **All devices** list has room for about 100,000 devices. With 76,000 saved devices it takes about 13 seconds to open.
- [CSI motion](CSI-motion) on a C5 separates movement from background less cleanly than on an S3, and its trigger scale is different. Do not copy a trigger value between the two boards.

## C5 and S3 compared

The frame counts come from both boards on channel 6 in the same room, over the same 15 s intervals, with no client on either access point. The CSI rows come from both boards on the same channel and trigger over 30 minutes.

| Metric | S3 | C5 | What it means |
|---|---|---|---|
| Cores | 2 | 1 | On a C5, scanning, detection and the mesh share one core. |
| Wi-Fi bands | 2.4 GHz | 2.4 and 5 GHz, one at a time | Only a C5 sees devices that use 5 GHz alone. |
| Bluetooth | 2.4 GHz | 2.4 GHz | No difference. |
| DSSS frames per 15 s | 5983 to 7279 | 5983 | Both radios hear the same air. |
| 802.11g frames per 15 s | 1129 | 3020 | The scanner sees only the frames its radio decodes. |
| 802.11n frames per 15 s | 3 to 12 | 194 to 666 | This depends on the channel. On channel 1 the S3 decoded 10120. Let the channel survey pick the channel. |
| CSI samples over the trigger | 21.7% | 1.6% | C5 scores run lower, so the two boards need different trigger values. |
| Default CSI trigger | 0.140 | 0.020 | Do not copy a value between the boards. |
| **All devices** list | About 103,000 devices | About 106,000 devices | Estimated from the memory free for the list after boot (6,204,296 bytes on the S3, 6,393,988 on the C5) at about 60 bytes per device. Neither board was filled to its limit. At 76,000 devices the list takes about 13 seconds to open on a C5. |

Three of these decide where each board goes: the bands it sees, the frames it decodes on your channel, and, on Beta, how cleanly CSI separates movement. The S3 separates movement better, so use an S3 where motion detection matters.

## Full reference

The pinout (pad-by-pad against the S3), the build details, and the chip-level notes are in [ESP32-C5.md](https://github.com/lukeswitz/AntiHunter/blob/main/docs/ESP32-C5.md) and [ESP32-C5-firmware-notes.md](https://github.com/lukeswitz/AntiHunter/blob/main/docs/ESP32-C5-firmware-notes.md).

---

The next page covers the RadarNode, a C5 board with a radar in place of the clock. If you do not have one, skip to [Full or Headless](Full-or-Headless).

← [DIGI node](DIGI-node) | **Part 1: Hardware** | [RadarNode](RadarNode) →
