> **Experimental.** The estimate depends on signal strength, which is noisy. Treat the position as an area, not a point.

Several nodes listen for the same device and record its signal strength and their own GPS position. With three or more nodes that have a GPS fix, the mesh estimates where the device is.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/triangulation.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/triangulation-phone.png">
    <img width="880" alt="Triangulation results" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/triangulation.png">
  </picture></a>
</p>

1. **The hunt**: the target, the duration, the time run and how many nodes report. **Peer link** reads **degraded** when fewer than two thirds of the nodes have clocks within 10 ms.
2. **A node's report**: its filtered signal, hits, quality, estimated distance, and GPS position with HDOP (GPS accuracy, lower is better). Quality rates how steady, strong and frequent the signal is.
3. **GPS**: the node has a GPS fix. Only nodes with GPS count toward the position.
4. **GPS-RSSI Validation**: compares the GPS distance between each pair of nodes with their signal-based distances.
5. **Position Estimated**: latitude, longitude, confidence, uncertainty and the method. **Open in Google Maps** shows it on a map.

## How it works

Signal strength falls with distance. Each node that hears the target reports the signal strength and its own position. The node turns each signal strength into an estimated distance, using the RF environment (below) and any calibration, and combines the distances into a position estimate and its error.

## Start

- **Web UI:** Scan tab → **Target Scan**. Tick **Triangulate** and pick the **RF Environment**. Then press **Start Scan**. The **Distance Tuning** sliders scale the Wi-Fi and Bluetooth distances.
- **Over mesh:** send the hunt to one node, which runs it with every other node on the mesh. One scan runs at a time on each node, so stop other scans first with `@ALL STOP`.

- `@AH01 TRIANGULATE_START:AA:BB:CC:DD:EE:FF:60` hunts the given MAC for 60 seconds. You can use a tracer ID (`T-xxxx`) instead of a MAC.
- `@AH01 TRIANGULATE_STOP` ends the run early. Each node sends its last readings before it leaves the run. If the node is still waiting for the other nodes to acknowledge the start, the command cancels the run.
- `@AH01 TRIANGULATE_RESULTS` returns the coordinates, the estimated error in meters, and a map link.

## RF environment

Add an environment number after the duration, such as `TRIANGULATE_START:AA:BB:CC:DD:EE:FF:60:3`. It sets how fast the signal is expected to fade with distance.

| Value | Environment | Use for |
|---|---|---|
| `0` | Open sky | Clear line of sight |
| `1` | Suburban | Light foliage, scattered buildings |
| `2` | Indoor (default) | Typical rooms, some walls |
| `3` | Indoor dense | Offices, many partitions |
| `4` | Industrial | Heavy obstruction, machinery |

## Calibration

For a better estimate, calibrate each node. Put a Wi-Fi access point or Bluetooth device a measured distance away, then send `@AH01 CALIBRATE:AA:BB:CC:DD:EE:FF:5` for 5 meters. The distance must be 0.5 to 100 meters. You can also use System → Settings → **Scanning** → **Distance calibration**, which calibrates this node or any mesh node.

The node you send `CALIBRATE` to listens for 30 seconds. To calibrate every node, send it to each node in turn, or use the web UI option for a mesh node. It needs at least 10 readings from the device, and it calibrates Wi-Fi and Bluetooth separately. The node answers in this order:

- `CALIBRATE_ACK:STARTED`, or `INVALID` or `BUSY` if it cannot start.
- `CALIBRATE_DONE:WIFI=<value>:BLE=<value>` when it finishes. A radio with too few readings shows `NONE`.
- `CALIBRATE_DONE:FAILED` if neither radio has enough readings. The old calibration stays.

`@AH01 CALIBRATE_RESET` clears the calibration. The node saves the result in its settings, which it also writes to the SD card. Send `@AH01 CALIBRATE_RESET` to clear the calibration, for example after you move the node.

## If the estimate is far off

Use three or more nodes with a GPS fix, spread around the target and not in a line. Pick the environment that matches the site, and calibrate each node at a known distance. A target that transmits rarely gives few readings, so run the hunt longer.
