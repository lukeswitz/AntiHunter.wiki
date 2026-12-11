**Exercise: find the device.** A device keeps showing up near your site and you do not know where it sits. Three nodes with GPS hunt it together and put it on a map.

| | |
|---|---|
| Players | **Operator:** runs the hunt from one node. **Red cell:** hides a phone or tag they own somewhere inside the node triangle. |
| Kit | Three or more nodes on one mesh, each with a GPS fix, spread around the area rather than in a line |
| Time | 45 minutes |

This uses [triangulation](Triangulation), which is experimental. Treat the result as an area, not a point.

This page follows the [field exercise](Field-exercises) layout.

## Objectives

1. Every node contributes a reading.
2. The hunt returns a position and an error estimate.
3. The red cell's hiding place is inside the estimated area.

## Setup

1. **GPS.** On each node, check System → Diagnostics for a GPS fix, or send `@ALL STATUS`. A node without a fix adds no reading.
2. **Target.** Get the device's MAC address from a scan, or a tracer ID (`T-xxxx`) from the [randomized MAC tracer](Randomized-MAC-tracer).
3. **Environment.** Pick the number that matches the site from the [triangulation](Triangulation) table. The default is `1`, suburban.
4. **Calibrate (optional).** Hold the target at a known distance from each node and send `@AH01 CAL AA:BB:CC:DD:EE:FF 5m` for 5 meters. After you move a node, send `@AH01 CALX`.

## Injects

| Time | Inject | What the nodes send | Operator decision |
|---|---|---|---|
| T+0 | The operator starts the hunt: `@AH01 TS AA:BB:CC:DD:EE:FF 2m` | Each node reports its readings: `T_D: <mac> Hits=<n> RSSI:<n>`, with GPS and HDOP when the node has a fix | Is every node reporting? If one is silent, check its GPS fix. |
| T+2 min | The hunt ends. The operator sends `@AH01 TRIANGULATE_RESULTS` | `T_F: ... GPS=<lat>,<lon> CONF=<pct> UNC=<m>`, then `T_C: MAC=<mac> Nodes=<n> ... URL=<link>` | Is the error (`UNC`, in meters) small enough to walk to? |
| T+5 min | The red cell moves the device to the far side of the area. | Run the hunt again. | Did the estimate follow the device? |

The node sends one command to every other node on the mesh, so you start the hunt on one node only. A longer hunt gathers more readings from a device that transmits rarely.

## Debrief

- How far was the estimate from the real hiding place?
- If the error was large, the readings disagreed. Add nodes, spread them out, use the same antenna and mount height on each, or calibrate them.
- Did the node layout leave a blind side?

See [Triangulation](Triangulation) for every setting and the environment table.

---

The last exercise sends the alerts from all of these scenarios to your phone.

← [Multi-node perimeter](How-to-run-several-nodes) | **Part 10: Field exercises** | [Alerts on your phone](How-to-get-alerts-on-your-phone) →
