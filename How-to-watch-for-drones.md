**Exercise: drone overwatch.** A drone keeps showing up over your site. Your nodes read the Remote ID it broadcasts: its ID, position, altitude, speed, and the pilot's position if the drone sends it.

| | |
|---|---|
| Players | **Operator:** runs the scan and reads the drone list. **Pilot:** flies a Remote ID drone they own, legally, near the site. Without a drone, run the injects as a tabletop discussion. |
| Kit | One or more nodes on your mesh channel. For the map, the [Command Center](https://github.com/TheRealSirHaXalot/AntiHunter-Command-Control-PRO) with its radio on the same channel |
| Time | 45 minutes |

Receiving a broadcast is not permission to approach an aircraft or its pilot. See [Drone Remote ID](Drone-Remote-ID) for how the detection works.

This page follows the [field exercise](Field-exercises) layout.

## Objectives

1. Every node hears the drone and reports it.
2. The drone and its pilot appear on the map.
3. The operator gets a drone alert on a phone.

## Setup

1. **Start the scan.** In the web UI, open Scan tab → **Drone RID Detection**, set **Scan Mode** (**Wi-Fi + BLE** is the default), set **Duration (s)** or tick **Forever**, and click **Start Scan**. Over the mesh, `@ALL DRONE_START:0` runs on every node until `STOP`. The node replies `DRONE_ACK:STARTED`, or `DRONE_ACK:BUSY` if another scan is running.
2. **IDs.** Give each node its own ID first. See [Multi-node perimeter](How-to-run-several-nodes).
3. **Alerts.** In the Command Center, open Alerts → **Remote alerts** → **Alert sources** → **Detections** → **Drone**, tick **Notify** (or **Critical**), and click **Save levels**. It starts off. Set up the phone channels in [Get alerts on your phone](How-to-get-alerts-on-your-phone).

## Injects

| Time | Inject | What the node sends | Operator decision |
|---|---|---|---|
| T+0 | The drone powers up and takes off. | `AH01: DRONE: AA:BB:CC:DD:EE:FF ID:<uavId> R-60 GPS:<lat>,<lon> ALT:<m> SPD:<m/s> OP:<lat>,<lon>`. `R-60` is the signal strength, in dBm. | Friendly, neutral, or hostile? Set its **Status** in the Command Center. |
| T+2 min | The drone flies over a second node. | The same line from that node's ID | Do both nodes agree on the position? |
| T+10 min | The drone lands and powers off. | After 120 seconds of silence: `AH01: DRONE_LOST: AA:BB:CC:DD:EE:FF ID:<uavId> AGE:<s>` | Log it, or keep watching for a relaunch? |
| Tabletop | A drone with no Remote ID flies over. | Nothing | What else would tell you it is there? |

The `GPS`, `ALT`, `SPD`, and `OP` fields appear only when the drone sent them.

## Where to read it

**On the node.** The scan result shows **Total Detections** and **Unique Drones**. Each drone card shows its MAC address, **UAV ID**, **UA Type**, signal, **Location**, **Altitude MSL**, **Height AGL**, **Speed**, **Heading**, **Status**, an **Operator** line, and **Last seen**. A drone not heard for 120 seconds shows a **Stale** badge. Each detection is also saved to `/drones.jsonl` on the SD card and listed under Data tab → **Drone Detections**.

**In the Command Center.** A line with a `GPS` position puts the drone on the Map. The **Drone Tracker & Inventory** drawer lists each drone heard in the last 15 minutes. An ADMIN or OPERATOR can set each drone to **Unknown**, **Friendly**, **Neutral**, or **Hostile**. Config → **FAA Registry** looks up aircraft details. To record every drone in Inventory, set `DRONES_RECORD_INVENTORY=true` in `apps/backend/.env` and restart the backend.

**With no Command Center.** Any Meshtastic app on your channel shows the `DRONE:` and `DRONE_LOST:` lines.

## Debrief

- Did every node hear the drone? While the scan runs, a node stays on Wi-Fi channel 6, so a drone on another channel goes unheard. See [Choosing a scan mode](Drone-Remote-ID#choosing-a-scan-mode) and **BLE long range**.
- If the drone showed on the node but not on the Map, its line had no `GPS` position.
- If the Map showed no drawer, the drone was last heard more than 15 minutes ago.
- Should a drone scan start on its own? Set the vibration scan to `drone` ([Vehicle tripwire](How-to-leave-a-node-in-a-vehicle)), or tick **Drone RID** under Sentinel tab → **Attack response** ([Defend your Wi-Fi](How-to-protect-your-wifi)).

---

The next exercise sets up several nodes on one private channel to cover a whole site.

← [Defend your Wi-Fi](How-to-protect-your-wifi) | **Part 10: Field exercises** | [Multi-node perimeter](How-to-run-several-nodes) →
