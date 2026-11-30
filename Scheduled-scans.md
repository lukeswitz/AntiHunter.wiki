A schedule lets a node run scans while nobody is with it, such as a drone watch every morning or a baseline every night. The node can run a scan at a set time, once or on a repeat from every 10 minutes to every 31 days, even with the web page closed. It holds up to eight schedules.

## Start

- **Web UI:** set up a scan on the Scan tab, then **Schedule this scan**.
- **Several nodes:** Scan tab → **Schedule** → **Fleet plan**, one row per node. See [How to run several nodes](How-to-run-several-nodes#6-plan-what-each-node-scans).
- **Over mesh:** `@AH01 SA targets at 21:00 daily for 10m` runs a 10-minute target scan every day at 21:00.

After `SA`, type the scan first, then any of the others:

| What you type | Meaning |
|---|---|
| scan | `targets`, `devices`, `probes`, `random`, `drone`, `deauth`, `baseline`, or `pcap` |
| `at` and a time of day | First start, in the node's local time, such as `at 21:00` or `at 9pm`. It is the next time that hour comes round. Add `tomorrow`, or a date such as `2027-06-01`, to pick the day |
| repeat | `once` (the default), `hourly`, `daily`, `weekly`, or `every` and a time, such as `every 6h`. From 10 minutes to 31 days |
| `for` and a time | How long the scan runs, such as `for 10m`. `for forever` runs until `X`. Left out, 5 minutes |
| radio | `wifi`, `ble`, or `both`. Left out, both |
| `ch` and channels | Wi-Fi channels, such as `ch 1-11` |
| `all` | With `probes`, sends every probe request to the mesh |

Two more examples:

- `@AH01 SA baseline at 21:00 daily for 9h` runs a baseline anomaly scan every night.
- `@AH01 SA drone at 06:00 daily for 16h` runs drone detection for 16 hours every day.

`@AH01 SL` sends one `SCHED_ITEM:<entry>:<next start>|<repeat>|<path>|<settings>` line per entry, then `SCHED_LIST:<n>` with the number of entries. The entries also print on the node's USB serial port. `@AH01 SD 1` deletes entry 1 and replies `SCHED_ACK:DELETED`, or `SCHED_ACK:NOT_FOUND`. `SA` replies `SCHED_ACK:OK`, or `SCHED_ACK:ERR` with the reason, such as `Schedule full` when the node already holds eight entries.

## The clock

A schedule runs on the node's local time. A Headless node runs schedules once its clock is set, from GPS or with `SETTIME` on USB serial. Without a clock, a scheduled scan does not fire. See [First setup](First-setup).

## If a schedule does not run

Confirm the node's clock is set and the time is in the future. The minimum interval for a repeating schedule is 600 seconds. A scan that is already running when a schedule comes due is not interrupted. The schedule waits and starts when that scan ends. The movement scan can interrupt a scheduled scan if you turn on **Interrupt scheduled scans**. See [Vibration and tamper](Vibration-and-tamper).

To see or delete schedules in the web UI, use the list beside **Schedule this scan**. For another node, use **Schedules on another node** under **Fleet plan**.

---

A schedule fires only when the node knows the time. The next page explains how the node keeps its clock and how to set it.

← [Attack response](Attack-response) | **Part 7: Unattended operation** | [Time and clock](Time-and-clock) →
