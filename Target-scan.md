The node alerts, in the web UI and over the mesh, when it hears a device on your watchlist. A watchlist entry can be a full MAC address, a vendor prefix (the first three bytes of a MAC), a tracer ID (`T-xxxx`), or a network name.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/target-scan.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/target-scan-phone.png">
    <img width="880" alt="Target scan results" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/target-scan.png">
  </picture></a>
</p>

1. **A hit**: marked **TARGET**, with its name, address and signal strength.
2. **Distance**: estimated from signal strength, plus or minus one standard deviation.
3. **Movement**: **Getting closer**, **Moving away** or **Steady**, from the signal change over the last minute. Tick **Movement** on the Scan tab to show it.

## How it works

During a target scan the node listens on the channels you set and compares every device it hears against your watchlist. A match raises an alert. The scan skips any device on the [allowlist](#allowlist).

## Start

- **Web UI:** Scan tab → **Target Scan**. Add entries under **Targets** (the list on that card), then press **Start Scan**.
- **Over mesh:** set the watchlist first, because a scan that is already running does not load a new list. Then start the scan:
  - `@ALL CT AA:BB:CC:DD:EE:FF T-00A3 MyNetwork` replaces the watchlist. Entries are separated by spaces. For a network name that has a space in it, separate the entries with `|` instead.
  - `@ALL SS both 5m ch 1-11` scans both radios for 5 minutes on channels 1 to 11 (a range such as `1-11`, or a list such as `1,6,11`). A node answers `SCAN_ACK:STARTED`, or `SCAN_ACK:BUSY` when another scan is running. One scan runs at a time.

To stop a scan before its time ends, send `@ALL X`.

## Results

A hit shows on the Results tab and goes over the mesh as `<node>: Target: <mac> RSSI:<n> Type:WiFi|BLE`. When the scan ends, the node sends `LIST_SCAN_DONE: Hits=<n> Unique=<n> Targets=<n> ...`. Hits go into the device list on the SD card. See [Results timeline](Results-timeline).

## Settings

| Setting | What it does | Default |
|---|---|---|
| Watchlist | MACs, vendor prefixes, tracer IDs, or network names to alert on | empty |
| Radio | `wifi`, `ble`, or `both` | both |
| Channels | Which Wi-Fi channels to scan, 1 to 14, and on a C5 also 36 to 165 | 1 to 11 on an S3. 1, 6, 11 and the non-DFS 5 GHz channels on a C5 |
| Duration | A time such as `5m`, up to 1 day. `forever` runs until `X` | 5 minutes |

Each target sends at most one mesh alert every 30 seconds, unless its signal changes by 5 dB or the node moves.

## Allowlist

The allowlist holds devices that the target scan, the [baseline](Baseline-anomaly), and mesh radio alerts ignore, such as your own gear. Add entries under Scan tab → **Allow list**.

## If a target never alerts

Confirm the device is on a channel you are scanning, and that it is not on the allowlist. A device weaker than the signal filter is dropped before it is checked. The filter is the weakest signal the node accepts, so lowering it to `-100` with `@ALL CR -100` lets weaker devices through. See [Settings](Settings).

## Reference

The [mesh command reference](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md) lists every scan command and value.

---

Many phones change their MAC address on a schedule, so a watchlist entry for one address stops matching. The randomized MAC tracer links those addresses back to one device and gives it an ID you can put on the watchlist.

← [Probe requests](Probe-requests) | **Part 4: Device detection** | [Randomized MAC tracer](Randomized-MAC-tracer) →
