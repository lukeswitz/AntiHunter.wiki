A heartbeat is a short status line a node sends to the mesh on a timer, so you know it is alive. Battery Saver is a mode that stops scanning and sends only a heartbeat, to make a battery last longer. They are two different things, and they send different lines.

## Status heartbeat

The status heartbeat is off by default. When you turn it on, the node sends this line at the interval you set:

```
AH01: Time:2026-11-23_18:05:00 Temp:41.0C GPS:<lat>,<lon>
```

The `GPS` part appears only when the node has a fix. The line also prints on the node's USB serial port.

| Setting | Value |
|---|---|
| Turn on or off | System tab → **Settings** → **Node & mesh** → **Mesh** must be on, then **Status heartbeat**. Or `@AH01 HB1` and `@AH01 HB0` |
| Interval | 1 to 60 minutes. The default is 30. Set it in the same row, or with `@AH01 HBI 10m` |

The node does not send the heartbeat while a triangulation runs.

Use a longer interval when many nodes share one channel. Every heartbeat uses LoRa airtime that alerts also need.

## Battery Saver

Battery Saver stops all scans, turns off Bluetooth, lowers the CPU clock from 240 MHz to 80 MHz, and pauses Sentinel. The mesh and the access point stay on. The node keeps reading GPS about twice a second. It sends this line at the interval you choose, in place of the status heartbeat:

```
AH01: HEARTBEAT: Temp:41C GPS:<lat>,<lon> Battery:SAVER
```

It shows `GPS:N/A` when the node has no fix.

| Setting | Value |
|---|---|
| Start | System tab → **Settings** → **Sensors & power** → **Battery saver**. Or `@AH01 BSS 10m` |
| Interval | 1 to 30 minutes. The default is 30 |
| Stop | The same switch, or `@AH01 BSX`. The clock returns to 240 MHz and Sentinel resumes |
| Check | `@AH01 BSQ` replies with `Enabled`, the interval and the time to the next heartbeat |

Because scanning stops, a movement alert cannot start a scan while Battery Saver is on. See [Vibration and tamper](Vibration-and-tamper). To keep watching and still save power, pick the **Relaxed** scan profile instead. See [Settings](Settings).

## If something does not work

- If no heartbeat arrives, check that **Mesh** is on and that the radio has a LoRa region. See [Meshtastic radio setup](Meshtastic-radio-setup).
- If you see nothing after you turned Battery Saver on, check that **Mesh** is on. The node sends `BATTERY_SAVER: ENABLED Interval:<n>min` when it starts, and the first `HEARTBEAT` right after.

---

After a node has run for a while, you want to read what it logged. Part 8 covers that data, starting with the Data tab.

← [Time and clock](Time-and-clock) | **Part 7: Unattended operation** | [Data explorer](Data-explorer) →
