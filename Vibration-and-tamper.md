The node has a vibration sensor. When the node is moved, it can send an alert over the mesh, start a scan on its own, or wipe its data. These are the actions that make a node useful when it is left unattended.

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

See [Leave a node in a vehicle](How-to-leave-a-node-in-a-vehicle) for the full walkthrough.

## Auto-erase on tamper

Wipes the node's settings and SD files if it is moved while auto-erase is on. It is off by default and needs an SD card. See [Secure wipe](Secure-wipe) for how to turn it on and the key it needs.

## If a scan starts on its own too often

Raise the cooldown so a bumpy ride or a breeze does not trigger a scan every few seconds. The vibration sensor has no sensitivity dial; the cooldown is how you control how often it acts.
