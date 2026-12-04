Remote ID is a message that drones broadcast with their ID, position and flight data. The node reads those broadcasts in the formats used under the US (FAA), European (EASA) and French rules. It reports the drone's ID, the operator's location, and flight data to the mesh and to `/drones.jsonl` on the SD card.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/drone-rid.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/drone-rid-phone.png">
    <img width="880" alt="Drone Remote ID results" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/drone-rid.png">
  </picture></a>
</p>

1. **Via BLE** names the radio that heard the drone. The tag before it is the aircraft type.
2. **Operator** shows the operator location type, the operator ID and the drone's description.

## How it works

Many drones must broadcast a Remote ID message with the aircraft's ID, position, altitude, speed, heading, and the operator's location. The node listens for these messages and records each drone it hears.

It listens for Wi-Fi Remote ID on channel 6. It reads Bluetooth 4 broadcasts. With **BLE long range** on, it also listens for Bluetooth 5 long range broadcasts.

## Start

- **Web UI:** Scan tab → **Drone RID Detection** → **Start Scan**.
- **Over mesh:** `@ALL DR 5m` listens for 5 minutes. `@ALL DR forever` runs until you send `@ALL X`. One scan runs at a time.

A drone goes over the mesh as `DRONE: <mac> ID:<uavId> R<rssi>`, with its position, altitude, speed and the operator's location when it sends them. `DRONE_LOST: <mac> AGE:<s>` follows when it stops broadcasting. The Data tab keeps them under **Drone detections**. See [Data explorer](Data-explorer).

## Choosing a scan mode

The node has one 2.4 GHz radio. When it listens for Wi-Fi and Bluetooth together, the two take turns on that radio, so each gets part of the listening time.

| Scan Mode | What the node listens to | Use it when |
|---|---|---|
| **Wi-Fi Only** | Wi-Fi channel 6, all of the time | The drones you expect send Wi-Fi Remote ID |
| **Wi-Fi + BLE** (default) | Wi-Fi channel 6 and Bluetooth, taking turns | You don't know which kind the drones send |
| **BLE Only** | Bluetooth, all of the time | The drones you expect send Bluetooth Remote ID |

A drone scan started over mesh always uses **Wi-Fi + BLE**.

**BLE long range** splits the Bluetooth time again, between ordinary Bluetooth and Bluetooth 5 long range. In one bench test, an S3 heard about 25 ordinary Bluetooth devices per scan window (one pass of listening) with it on and 31 with it off. It has no effect in **Wi-Fi Only**. Turn it on only if you expect drones that broadcast Bluetooth 5 long range. Set it with the switch at the top of the Scan tab, or with `@ALL BL5 on`.

## Reading the results

Each drone shows its UAV ID, type, signal strength, altitude, speed, heading, and the operator's location when the drone broadcasts it. A drone that broadcasts no position shows `n/a` for location but still reports its ID and flight data.

> [!NOTE]
> Reception of broadcast Remote ID is permitted in most places, but acting on it may not be. See the [legal disclaimer](https://github.com/lukeswitz/AntiHunter/blob/main/README.md#legal-disclaimer). Receiving a Remote ID is not permission to approach or interfere with an aircraft or its operator.

## If no drones appear

The node reads Wi-Fi Remote ID only on channel 6. It hears Bluetooth 5 long range only with **BLE long range** on. See [Choosing a scan mode](#choosing-a-scan-mode). A drone with Remote ID turned off, or one built before Remote ID rules took effect, broadcasts nothing.

---

The scans in this part tell you what is around the node right now. Part 5 watches an area over time and tells you what changed, starting with the baseline anomaly scan.

← [Randomized MAC tracer](Randomized-MAC-tracer) | **Part 4: Device detection** | [Baseline anomaly](Baseline-anomaly) →
