The command reference lists the commands a node accepts over the mesh and on its USB serial port. Each group below links to its full list of commands, arguments and replies.

## How to address a node

Start the message with the target, then the command. Arguments follow the command name after a `:`.

| Target | Reaches | Example |
|---|---|---|
| `@ALL` | Every node that hears the message | `@ALL STATUS` |
| `@AH01` | One node, by its node ID | `@AH01 INCIDENTS:50` |

A node ID is 2 to 5 letters or digits. Command names and node IDs are not case sensitive. Type argument keywords, such as `FOREVER`, in uppercase. A line is at most 230 characters.

Every node that receives a command replies with its node ID first, such as `AH01: <reply>`. A node ignores a line that does not start with a target.

## Command groups

| Group | What it covers | Full list |
|---|---|---|
| Core | Status, summary, stopping scans, and clearing the mesh queue | [Core](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#core) |
| Config | Node ID, target list, signal floor, Wi-Fi channels, deduplication, campaigns and database clears | [Config](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#config) |
| Scan | Target, device, baseline, drone, probe and capture scans, SD card repair, and scheduled scans | [Scan](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#scan) |
| Triangulation | Starting, stopping and reading a location estimate, and calibrating distance | [Triangulation](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#triangulation) |
| Erase | Erase key, wipe, factory reset and auto-erase | [Erase](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#erase) |
| Tamper and vibration | Movement alerts and a scan that starts when the node moves | [Tamper and vibration](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#tamper-and-vibration) |
| Power | Battery Saver and the status heartbeat | [Power](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#power) |
| Sentinel | Starting and tuning detectors, incidents, and known radios | [Sentinel](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#sentinel) |
| CSI motion | Motion detection on the Beta branch, for the C5 | [CSI motion](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#csi-motion-beta-c5) |
| USB serial only | Fleet listing and sending a command to another node from the USB port | [USB serial only](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md#usb-serial-only) |

The USB serial only commands take no `@` prefix. You type them on the USB port.

For the web UI's HTTP routes, see the [API reference](https://github.com/lukeswitz/AntiHunter/blob/main/docs/api-reference.md).
