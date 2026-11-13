A node can read the Remote ID broadcast a drone sends: its ID, position, altitude, speed, and the operator's position when the drone sends it. This guide starts a drone scan on one or more nodes, shows where each drone appears in the node's web UI and in the Command Center, and sends drone alerts to your phone.

See [Drone Remote ID](Drone-Remote-ID) for how the detection works. Receiving a broadcast is not permission to approach an aircraft or its operator.

## What you need

- A node with its radio on your mesh channel.
- For the map and the drone list: the [Command Center](https://github.com/TheRealSirHaXalot/AntiHunter-Command-Control-PRO) with its radio on the same channel.

## 1. Start the scan on a node

- **Web UI:** Scan tab → **Drone RID Detection** → set **Scan Mode** (**Wi-Fi Only**, **Wi-Fi + BLE**, or **BLE Only**; **Wi-Fi + BLE** is the default) → set **Duration (s)** or tick **Forever** → **Start Scan**.
- **Over mesh:** `@AH01 DRONE_START:300` listens for 300 seconds. `0` runs until `STOP`. The mesh command listens on both radios.

The node replies `DRONE_ACK:STARTED`, or `DRONE_ACK:BUSY` if another scan is running. Only one scan runs at a time, so send `@AH01 STOP` first. While the scan runs, the node stays on Wi-Fi channel 6. To pick a scan mode and decide on **BLE long range**, see [Choosing a scan mode](Drone-Remote-ID#choosing-a-scan-mode).

## 2. Watch from more than one node

Send the command to every node: `@ALL DRONE_START:300`. Each node scans on its own and reports what it hears. Give each node its own ID first. See [Run several nodes](How-to-run-several-nodes). To start a drone scan after a bump, set the vibration scan to `5`. See [Leave a node in a vehicle](How-to-leave-a-node-in-a-vehicle). To start one after a confirmed attack, tick **Drone RID** under Sentinel tab → **Attack response**. See [Protect your Wi-Fi](How-to-protect-your-wifi).

## 3. Read it on the node

The scan result shows **Total Detections** and **Unique Drones**. Each drone card shows its MAC address, **UAV ID**, **UA Type**, signal strength, **Location**, **Altitude MSL**, **Height AGL**, **Speed**, **Heading**, **Status**, an **Operator** line with the operator's position, type, and ID when the drone sends them, and **Last seen**. A drone not heard for 120 seconds shows a **Stale** badge.

The node also writes each detection to `/drones.jsonl` on the SD card. Data tab → **Drone detections** lists them with **Time**, **MAC**, **RSSI**, **UAV ID**, **Type**, **Lat**, and **Lon**.

## 4. Read it in the Command Center

The node sends the first sighting of each drone to the mesh as one line:

```
AH01: DRONE: AA:BB:CC:DD:EE:FF ID:<uavId> R-60 GPS:<lat>,<lon> ALT:<m> SPD:<m/s> OP:<lat>,<lon>
```

The `GPS`, `ALT`, `SPD`, and `OP` fields appear only when the drone sent them. When the drone is gone for 120 seconds, the node sends `AH01: DRONE_LOST: AA:BB:CC:DD:EE:FF ID:<uavId> AGE:<s>`.

A line with a `GPS` position puts the drone on the Map. The **Drone Tracker & Inventory** drawer opens by itself and lists each drone that was heard in the last 15 minutes, with **Status**, **Node**, **Coordinates**, **Altitude**, **Speed**, **Signal**, **Operator**, and **Heading**. Click a drone on the map to open the drawer again. A **Tracks** button on the map shows or hides it. An ADMIN or OPERATOR can set each drone to **Unknown**, **Friendly**, **Neutral**, or **Hostile** in the **Status** column.

A drone line with no position does not appear on the map. It comes through as an alert, which the next section covers.

To look up aircraft details, use Config → **FAA Registry**: **Online Lookup** and **Offline Dataset**. To record every drone detection in Inventory, set `DRONES_RECORD_INVENTORY=true` in `apps/backend/.env` and restart the backend.

## 5. Get drone alerts

In the Command Center, open Alerts → **Remote alerts** → **Alert sources** → **Detections** → **Drone**, tick **Notify** (or **Critical**), and click **Save levels**. It starts off. This row covers each new drone, with or without a position, a drone lost, and Remote ID relay lines. Set up the phone channels in [Get alerts on your phone](How-to-get-alerts-on-your-phone).

With no Command Center, any Meshtastic app on your channel shows the `DRONE:` and `DRONE_LOST:` lines.

## If no drones appear

- If the node reports `DRONE_ACK:BUSY`, another scan is running. Send `STOP`, then start the drone scan.
- If the scan runs and finds nothing, the drone may not broadcast Remote ID, or it may broadcast on another channel, since the node stays on channel 6.
- If a drone shows on the node but not on the Map, its line had no `GPS` position.
- If the Map shows no drawer, the drone was last heard more than 15 minutes ago.
