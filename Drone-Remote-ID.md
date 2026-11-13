The node reads drone Remote ID broadcasts in the FAA, EASA, and French formats. It reports the drone's ID, the operator's location, and flight data to the mesh and to `/drones.jsonl` on the SD card.

<p align="center">
  <img width="880" alt="Drone Remote ID results" src="https://github.com/lukeswitz/AntiHunter/raw/main/docs/img/drone-rid.jpg" />
</p>

## How it works

Many drones must broadcast a Remote ID message with the aircraft's ID, position, altitude, speed, heading, and the operator's location. The node listens for these messages and records each drone it hears.

It listens for Wi-Fi Remote ID on channel 6. It reads Bluetooth 4 broadcasts. With **BLE long range** on, it also listens for Bluetooth 5 long range broadcasts.

## Start

- **Web UI:** Scan tab → **Drone RID Detection** → **Start Scan**.
- **Over mesh:** `@ALL DRONE_START:300` listens for 300 seconds.

## Reading the results

Each drone shows its UAV ID, type, signal strength, altitude, speed, heading, and the operator's location when the drone broadcasts it. A drone that broadcasts no position shows `n/a` for location but still reports its ID and flight data.

> [!NOTE]
> Reception of broadcast Remote ID is permitted in most places, but acting on it may not be. See the [legal disclaimer](https://github.com/lukeswitz/AntiHunter/blob/main/README.md#legal-disclaimer). Receiving a Remote ID is not permission to approach or interfere with an aircraft or its operator.

## If no drones appear

The node reads Wi-Fi Remote ID only on channel 6. It hears Bluetooth 5 long range only with **BLE long range** on: Scan tab switch, or `@ALL BLE_LONGRANGE:1`. A drone with Remote ID turned off, or one older than the requirement, broadcasts nothing.
