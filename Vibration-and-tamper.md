The node has a vibration sensor. When the node is moved, it can send an alert over the mesh, start a scan on its own, or wipe its data.

## Mesh alert on vibration

Sends a message to every radio on your channel the moment the node is moved.

- **Web UI:** System → Settings → **Sensors & power** → **Mesh alert**.
- **Over mesh:** `@AH01 VIBRATION_ON`, or `@AH01 VIBRATION_OFF` to stop. `@AH01 VIBRATION_STATUS` reports the current state.

## Scan on vibration

Runs one scan when the node is disturbed. Pick the scan, how long it runs, and how long to wait before it can run again.

`@AH01 VIBSCAN_SET:1:8:300:600` turns it on and runs a 300-second packet capture, with a 600-second cooldown.

| Value | Meaning |
|---|---|
| `1` | On (`0` off) |
| `8` | Which scan: `1` discovery, `2` probe, `3` MAC tracer, `4` target, `5` drone, `6` deauth, `7` baseline, `8` packet capture |
| `300` | Scan length in seconds. `0` runs until `STOP`, except packet capture (mode 8), which needs a set number |
| `600` | Seconds before it can trigger again, 5 to 86400 |

Add a fifth value to let the vibration scan interrupt a [scheduled scan](Scheduled-scans): `@AH01 VIBSCAN_SET:1:8:300:600:1`. The interrupted scan resumes afterward if at least 10 seconds of it were left. With `0`, a vibration that happens during any running scan does not start a new one. If you leave the fifth value out, the node keeps the stored setting. `@AH01 VIBSCAN_STATUS` reports the current settings. A packet capture that a vibration starts is an automatic capture, held to the limits on [Packet capture](Packet-capture).

See [Leave a node in a vehicle](How-to-leave-a-node-in-a-vehicle) for the full walkthrough.

## Auto-erase on tamper

Wipes the node's settings and SD files if it is moved while auto-erase is on. It is off by default and needs an SD card. See [Secure wipe](Secure-wipe) for how to turn it on and the key it needs.

## If a scan starts on its own too often

Raise the cooldown so a bumpy ride or a breeze does not start a scan every few seconds. The node has no software sensitivity setting. The cooldown sets how often it acts, and the trimpot on the sensor sets how hard a knock it needs. The [Operator's Guide](https://github.com/lukeswitz/AntiHunter/blob/main/docs/AntiHunter-Operators-Guide.pdf) §12.2 covers the trimpot.
