You command a node by sending it a short text message from any radio on its channel, or by typing the same line on its USB serial port. This page shows how to write those lines. Each feature page gives the commands for that feature, and each group below links to its full list of commands, arguments and replies.

## How to address a node

Start the message with the target, then the command's short name, then any settings as words with spaces between them, such as `@ALL DS both 5m`.

| Target | Reaches | Example |
|---|---|---|
| `@ALL` | Every node that hears the message | `@ALL ST` |
| `@AH01` | One node, by its node ID | `@AH01 IN 50` |

| Setting | Words | Example |
|---|---|---|
| Radio | `wifi`, `ble`, or `both`. Left out, the node uses both | `wifi` |
| Time | A number with `s`, `m`, `h`, or `d`. `forever` runs until `X` | `30s`, `10m`, `forever` |
| Channels | `ch`, then a list or a range | `ch 1,6,11`, `ch 1-11` |
| Switch | `on` or `off` | `on` |

A node ID is 2 to 5 letters or digits. Nothing you type is case sensitive. A line is at most 230 characters.

Every node that receives a command replies with its node ID first, such as `AH01: <reply>`. A node ignores a line that does not start with a target.

## Command groups

| Group | What it covers | Full list |
|---|---|---|
| Core | Status, summary, stopping scans, and clearing the mesh queue | [Core](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#core) |
| Config | Node ID, manual position, target list, signal floor, Wi-Fi channels, deduplication, campaigns and database clears | [Config](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#config) |
| Scan | Target, device, baseline, drone, probe and capture scans, SD card repair, and scheduled scans | [Scan](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#scan) |
| Triangulation | Starting, stopping and reading a location estimate, and calibrating distance | [Triangulation](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#triangulation) |
| Erase | Erase key, wipe, factory reset and auto-erase | [Erase](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#erase) |
| Tamper and vibration | Movement alerts and a scan that starts when the node moves | [Tamper and vibration](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#tamper-and-vibration) |
| Power | Battery Saver and the status heartbeat | [Power](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#power) |
| Sentinel | Starting and tuning detectors, incidents, and known radios | [Sentinel](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#sentinel) |
| CSI motion | Motion detection, in Beta firmware on the S3 and the C5 | [CSI motion](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#csi-motion-beta) |
| USB serial only | Fleet listing and sending a command to another node from the USB port | [USB serial only](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#usb-serial-only) |

The USB serial only commands take no `@` prefix. You type them on the USB port.

For the web UI's HTTP routes, see the [API reference](https://github.com/lukeswitz/AntiHunter/blob/main/docs/api-reference.md).

---

Before you run your first scan, check the settings that every scan uses: the signal filter and the Wi-Fi channels.

← [USB serial](USB-serial) | **Part 3: Controls** | [Settings](Settings) →
