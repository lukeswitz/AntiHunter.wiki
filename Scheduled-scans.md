The node can run a scan at a set time, once or on a repeat from every 10 minutes to every 31 days, even with the web page closed. It holds up to eight schedules.

## Start

- **Web UI:** set up a scan on the Scan tab, then **Schedule this scan**.
- **Several nodes:** Scan tab → **Schedule** → **Fleet plan**, one row per node. See [How to run several nodes](How-to-run-several-nodes#6-plan-what-each-node-scans).
- **Over mesh:** `@AH01 SCHED_ADD:2027-06-01T21:00|86400|/scan|mode=2&secs=600` runs a 10-minute target scan every day at 21:00.

| Value | Meaning |
|---|---|
| `2027-06-01T21:00` | First start, in the node's local time |
| `86400` | Seconds between runs. `0` runs once. Minimum 600, maximum 2678400 (31 days) |
| `/scan` | Which scan: `/scan` target scan, `/sniffer` device discovery and the other `/sniffer` scans, `/drone` drone detection |
| `mode=2&secs=600` | The scan's own settings, joined with `&`. Here: radio (`0` Wi-Fi, `1` Bluetooth, `2` both) and run length in seconds |

The settings depend on the scan. Two more examples:

- `@AH01 SCHED_ADD:2027-06-01T21:00|86400|/sniffer|detection=baseline&secs=32400` runs a baseline anomaly scan. `/sniffer` takes `detection=` with `device-scan` (the default), `deauth`, `baseline`, `randomization-detection`, `probe-scan`, `drone-detection` or `pcap`. It also takes `deviceScanMode` for device discovery.
- `@AH01 SCHED_ADD:2027-06-01T06:00|86400|/drone|droneScanMode=2&secs=57600` runs drone detection for 16 hours. `droneScanMode` is `0` Wi-Fi, `1` Bluetooth, or any other value for both.

The [API reference](https://github.com/lukeswitz/AntiHunter/blob/main/docs/api-reference.md) lists every setting for each scan.

`@AH01 SCHED_LIST` sends one `SCHED_ITEM:<entry>:<next start>|<repeat>|<path>|<settings>` line per entry, then `SCHED_LIST:<n>` with the number of entries. The entries also print on the node's USB serial port. `@AH01 SCHED_DEL:1` deletes entry 1 and replies `SCHED_ACK:DELETED`, or `SCHED_ACK:NOT_FOUND`. `SCHED_ADD` replies `SCHED_ACK:OK`, or `SCHED_ACK:ERR` with the reason, such as `Schedule full` when the node already holds eight entries.

## The clock

A schedule runs on the node's local time. A Headless node runs schedules once its clock is set, from GPS or with `SETTIME` on USB serial. Without a clock, a scheduled scan does not fire. See [First setup](First-setup).

## If a schedule does not run

Confirm the node's clock is set and the time is in the future. The minimum interval for a repeating schedule is 600 seconds. A scan that is already running when a schedule comes due is not interrupted. The schedule waits and starts when that scan ends. The movement scan can interrupt a scheduled scan if you turn on **Interrupt scheduled scans**. See [Vibration and tamper](Vibration-and-tamper).

To see or delete schedules in the web UI, use the list beside **Schedule this scan**. For another node, use **Schedules on another node** under **Fleet plan**.
