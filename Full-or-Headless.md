Before you flash, decide which build to put on the node. AntiHunter comes in two builds. Full runs a Wi-Fi access point with a web UI on it. Headless has no access point, and you control it over the mesh or USB serial. Both run the same detectors, with one exception in the table.

| | Full | Headless |
|---|---|---|
| Wi-Fi access point | Yes. Visible unless you turn on **Hidden network** | None |
| Web UI and HTTP API | Yes | No |
| Mesh commands and USB serial | Yes | Yes |
| [Command Center](Command-Center) | Yes | Yes |
| Results | Results tab and `/last_results.txt` on SD | `/last_results.txt` on SD |
| Logs and packet captures | Download in the web UI, or take out the SD card | Take out the SD card |
| Allowlist | Set in the web UI | No command sets it |
| Alert when someone copies the node's access point | Yes | No. It has no access point |
| Scheduled scans | Yes, once the clock is set | Yes, once the clock is set |

Both builds set a new random Wi-Fi station address, Wi-Fi access point address, and Bluetooth address every time they start, before the radios turn on. The node's own scans and probes therefore do not send the addresses burned into the chip.

## Choosing a build

Flash **Headless** when the node must not show up as a Wi-Fi network, or when you control it from a Command Center or a radio on your channel.

Flash **Full** when you want any of these on that node:

- The web UI or the [HTTP API](https://github.com/lukeswitz/AntiHunter/blob/main/docs/api-reference.md)
- Its logs and packet captures downloaded over Wi-Fi
- The [allowlist](Target-scan)
- An alert when someone copies its access point

## With several nodes

You need the web UI on one node at most. Full and Headless nodes work together on one channel, so pick one of these setups:

| Setup | How you control the nodes |
|---|---|
| One Full node, the rest Headless | Join the Full node's Wi-Fi. System tab → **Fleet** lists every node, with **Status**, **Stop** and **Schedules** for each. Scan tab → **Schedule** → **Fleet plan** puts scans on any node. The Full node sends each command to the others over the mesh |
| A [Command Center](Command-Center), every node Headless | The Command Center sends commands over the mesh, through a Meshtastic radio on its USB port. It never uses a node's access point or web UI |
| No web UI, every node Headless | Send commands such as `@AH02 STATUS` from any radio on your channel |

With one Full node, only that node shows up as a Wi-Fi network. Keep it with you, and put the Headless nodes in the field. From its web UI you start, stop and schedule scans on the other nodes, run campaigns, and calibrate them. Settings and erase commands go to each node directly, with `@<node>` from a radio on your channel. See [Fleet management](Fleet-management).

The Command Center keeps and exports the detections the nodes send it. Full logs and packet captures stay on each node's SD card.

## Headless clock

Scheduled scans need the clock. A Headless node sets it from GPS, or from `SETTIME:<unix seconds>` on USB serial. See [Time and clock](Time-and-clock).

## Switching builds

The build is set when you flash. To switch, reflash the node with the other build from the [Web Flasher](https://lukeswitz.github.io/AntiHunter/). Your settings are stored on the node. Flashing with **Erase device** on clears them and makes a new erase key.

---

With a build chosen, flash it onto the node from your browser.

← [RadarNode](RadarNode) | **Part 2: Installation** | [Flash a node](Flash-a-node) →
