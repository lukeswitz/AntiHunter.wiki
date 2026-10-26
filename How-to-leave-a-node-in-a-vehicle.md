A node left in a parked car can tell you when someone disturbs it and record what is nearby at that moment. The vibration sensor triggers on movement; the node then sends you an alert over the mesh and runs a scan you chose in advance, such as a packet capture or a device scan.

This guide sets that up. It assumes the node is flashed, the LoRa region is set, and you can reach it from the web UI or over the mesh.

## 1. Power the node

Use a regulated 5 V supply wired to the car, or a battery pack sized for how long you will leave it. A node runs on battery with no internet. If you want the smallest radio footprint, flash the Headless build so the node has no Wi-Fi access point; you then control it over the mesh. See [Full or Headless](Full-or-Headless).

## 2. Confirm the vibration alert

The vibration alert sends a mesh message the moment the node is moved. It is on by default; this step confirms it.

- **Web UI:** System → Settings → **Sensors & power** → **Mesh alert**.
- **Over mesh:** `@AH01 VIBRATION_ON` (or `VIBRATION_OFF` to turn it off).

## 3. Set the scan that runs on a bump

Pick one scan to run when the node is disturbed, how long it runs, and how long to wait before it can run again.

- **Web UI:** System → Settings → **Sensors & power** → **Scan on vibration**. Choose the scan, the duration, and the cooldown.
- **Over mesh:** `@AH01 VIBSCAN_SET:1:8:300:600` turns it on, runs a 300-second packet capture, and waits 600 seconds before it can run again.

The four values after `VIBSCAN_SET` are:

| Value | Meaning |
|---|---|
| `1` | On (`0` turns it off) |
| `8` | Which scan to run (see the table below) |
| `300` | How long the scan runs, in seconds. `0` runs until you send `STOP`. Packet capture needs a set number here |
| `600` | Seconds before it can trigger again, 5 to 86400 |

| Scan number | Runs |
|---|---|
| `1` | Device discovery |
| `2` | Probe request scan |
| `3` | Randomized MAC tracer |
| `4` | Target scan |
| `5` | Drone detection |
| `6` | Deauth detection |
| `7` | Baseline anomaly |
| `8` | Packet capture |

For a car, packet capture (`8`) records nearby Wi-Fi traffic to SD for later, and device discovery (`1`) logs which phones and tags were present. Pick the one that fits what you need to know. The node runs one scan per trigger.

## 4. Check the setup

Send `@AH01 VIBSCAN_STATUS`. The node replies with the current state, for example `VIBSCAN_STATUS: En:1 Mode:8 Dur:300s Cd:600s Pre:0`.

## 5. Leave it

When the car is disturbed, the node sends the vibration alert to every radio on your channel and starts the scan. The results are saved to SD and, for most scans, sent to the mesh. Read them from the [Data tab](Web-UI-tour) or with `@AH01 SUMMARY`.

## Notes

- A scan already running is not interrupted by a bump unless you turn on **Interrupt scheduled scans**.
- Set the cooldown long enough that a bumpy road does not start a scan every few seconds.
- To wipe the node if it is taken, turn on auto-erase on tamper. See [Secure wipe](Secure-wipe).

See [Vibration and tamper](Vibration-and-tamper) for the full settings.
