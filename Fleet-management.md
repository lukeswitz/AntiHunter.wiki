One node covers one spot. To cover a site, you place several nodes and control them from one place. Fleet management lets one node see every node on your channel and send commands to them. Each node keeps a list of the nodes and radios it hears. When you give a node a command for another node, it puts the command on the mesh, and the radios carry it across.

## What you need

- Two or more nodes with the mesh turned on (System tab → **Settings** → **Node & mesh** → **Mesh**).
- Every radio on the same channel and key. See [Meshtastic radio setup](Meshtastic-radio-setup).
- A different node ID on each node. See [How to run several nodes](How-to-run-several-nodes#2-give-each-node-a-unique-id).

## Nodes on the channel

On a Full node, open the System tab → **Fleet**. It lists two groups:

- **Nodes** have an ID of 2 to 5 letters or digits. Each row shows the node's mode, scan state, hits, uptime, temperature and GPS, taken from its `STATUS` and heartbeat lines. A node counts as online if the list heard it in the last 2 minutes.
- **Other mesh radios** are every other sender on the channel, including the radio paired with this node.

**Ping Nodes** sends `@ALL STATUS`, so every node answers and appears in the list. **Clear** empties both groups. The list holds 48 entries. A node stays on it after it goes quiet and after a reboot. Other radios drop off after 15 minutes of silence.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/fleet.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/fleet-phone.png">
    <img width="880" alt="System tab, Fleet" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/fleet.png">
  </picture></a>
</p>

1. **Ping Nodes** sends `@ALL STATUS`, and every node answers.
2. **This node** shows its ID, its type and **Online**. A node not heard for 2 minutes shows **Stale**.
3. **Another node** shows its mode, uptime, temperature and hits. **Status**, **Stop** and **Schedules** act on that node over the mesh.

On a Full or Headless node, type `FLEET` in a USB serial monitor at `115200`. The node prints one JSON line with itself, then each node and each other radio it has heard.

## Commands to another node

One Full node can control Headless nodes from its web UI. A fleet with no Full node works from the other rows. See [Full or Headless](Full-or-Headless#with-several-nodes).

| From | How | Build |
|---|---|---|
| The web UI | **Status**, **Stop** and **Schedules** on each node in the **Fleet** card. Scan tab → **Schedule** → **Fleet plan** for scans. The scheduler's node picker. Campaigns on several nodes. Remote calibration | Full |
| USB serial | `FLEET_SEND`, the node ID, then the command as you would type it after `@<node>` | Full and Headless |
| HTTP | `POST /api/fleet/send` with `node` and `cmd`. See the [API reference](https://github.com/lukeswitz/AntiHunter/blob/main/docs/api-reference.md) | Full |
| A radio on your channel, or the [Command Center](Command-Center) | The command with `@<node>` in front, such as `@AH02 ST`. This is an ordinary mesh command, not a fleet command | Full and Headless |

For example, type this in a USB serial monitor on AH01 to run a 5-minute device scan on AH02:

```
FLEET_SEND AH02 DS both 5m
```

AH01 replies `FLEET_SEND:200 Sent to AH02`. AH02's answer then appears on the same monitor as `[MESH RX] AH02: DEVICE_SCAN_ACK:STARTED`. In the web UI, the answers show on the **Fleet plan** rows and the node's **Schedules** list.

`<node>` is a node ID, or `ALL`. It cannot be the node you are typing on. `<command>` is one of these:

| Command | What it does |
|---|---|
| `STATUS`, `STOP` | Reports status, or stops every scan |
| `DEVICE_SCAN_START:`, `SCAN_START:` | Starts a device discovery or a target scan |
| `SCHED_ADD:`, `SCHED_LIST`, `SCHED_DEL:` | Adds, lists or deletes scheduled scans |
| `CAMPAIGN_START:`, `CAMPAIGN_STOP`, `CAMPAIGN_STATUS` | Starts, stops or reports a campaign |
| `BLE_CLASSIFY:` | Turns Bluetooth labeling on or off |
| `CALIBRATE:`, `CALIBRATE_RESET` | Sets or clears distance calibration |

The node refuses every other command, including erase and settings commands. The reply is `FLEET_SEND:<code> <reason>`:

| Code | Meaning |
|---|---|
| `200` | Sent |
| `400` | Bad node ID, or a command that is not on the list |
| `409` | Mesh is off |
| `413` | The line is too long for one mesh message |
| `503` | The mesh is busy. Send it again |

## Nodes out of range

Every node keeps the fleet commands it hears for other nodes. If the node a command is for does not answer within 8 to 16 seconds, a node that heard the command sends it on, up to 3 hops. The answer comes back the same way. A node runs each command once, however many copies reach it. This works the same with Meshtastic and MeshCore radios.

## Missed commands

A node that is on but missed a command asks for it. It does this when it hears two other nodes answer a command it never received. It then runs the command. A scan arrives with the time it has left. A node that was off does not get the commands it missed.

## Device results from other nodes

When you start a device discovery on another node with `FLEET_SEND`, the **Fleet plan** or `/api/fleet/send`, that node sends every device it finds back over the mesh. Your node keeps one entry per device. Each entry lists the nodes that saw the device. For each node, your node shows the signal strength (RSSI) and a distance estimated from that signal.

- **Results tab** (Full): a device your node also saw gets one chip per node, such as `AH02 -71 dBm ~8.4 m`. Devices that only other nodes saw are listed under **Fleet devices**. **Clear** empties the list.
- **USB serial**: each new device prints a line such as `[FLEET DEV] AH02 saw BLE AA:BB:CC:DD:EE:FF -70 dBm ~12.3 m, new (57 devices)`. A second node that sees the same device prints a line with `also seen by`. `FLEET_DEVICES` prints the whole list.
- **Missing data**: the node running the scan numbers its messages, and `SCAN_DONE` says how many it sent. Your node asks again for any it missed, and keeps asking while answers arrive. Then it prints `[FLEET DEV] AH02 scan complete` or `scan incomplete`. `STOP` ends the asking.
- **Out of range**: a node that passed your scan command on also passes that node's devices back to you.

Measured with two nodes and about 100 devices per scan. Every device arrived in both tests.

| Radio | Characters per message | Devices per message | Messages for 100 devices | Time on air for a full message |
|---|---|---|---|---|
| Meshtastic, LongFast | 230 | about 8 | 13 | about 2.1 s |
| MeshCore, SF7 at 62.5 kHz | 150 | about 5 | 19 | about 0.6 s |

The list holds 1,024 devices, with up to 8 nodes for each device. When it is full, the device that was heard longest ago is dropped. The list is kept until the node restarts. Devices from scans you did not start, such as scheduled scans, are added too. Your node does not ask for missing messages from those scans.

## What the nodes announce on their own

| Line | What it is | How often |
|---|---|---|
| `FLEET_AP:<mac>` | A Full node's access point address. The other nodes use it to avoid flagging that access point as an evil twin | 12 to 15 seconds after boot, then every 3 hours. Also 2 to 5 seconds after it hears a new node or a changed address, at least 30 seconds after its last send |
| `FLEET_RADIO:<node>:<name>` | The short name a node's Meshtastic radio puts in front of each line. Sentinel uses it to skip your own radios | 2 to 5 seconds after a node first sees a peer's name, then at most every 3 hours per peer |
| `Time:... Temp:... GPS:...` | The status heartbeat | Off by default. Turn it on and set the interval under **Node & mesh** → **Status heartbeat**, from 1 to 60 minutes. The default is 30 |

## If something does not work

- If the **Fleet** card shows no other node, click **Ping Nodes**. Then check that every radio carries the same channel and key.
- If a **Fleet plan** row says **No answer from AH02 yet**, no answer came within 3 minutes. Check that node's schedule later with **Show**.
- If `FLEET_SEND` replies `409`, type `MESH_ON` on USB serial, or turn the mesh on under **Node & mesh**.

See [How to run several nodes](How-to-run-several-nodes) for a full exercise, [Scheduled scans](Scheduled-scans) for the schedule fields, and the [mesh command reference](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md) for every command.

---

With three or more nodes that have a GPS fix, the fleet can estimate where a device is. The next page shows how.

← [Secure wipe](Secure-wipe) | **Part 9: Multiple nodes** | [Triangulation](Triangulation) →
