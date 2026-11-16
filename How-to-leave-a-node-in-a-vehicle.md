**Exercise: vehicle tripwire.** Someone gets into your parked car while you are away. The node in the car tells you the moment it moves, and records who was around.

| | |
|---|---|
| Players | **Operator:** sets up the node and reads the alerts. **Red cell:** plays the intruder with their own phone. |
| Kit | One node with an SD card, power for the car, and a Meshtastic or MeshCore radio or app on your channel |
| Time | 30 minutes |

## Objectives

1. The operator gets a movement alert within seconds of the car being disturbed.
2. The node starts a recording on its own, without the operator touching it.
3. After the exercise, the operator can say what the node saw and when.

## Setup

1. **Power.** Use a regulated 5 V supply wired to the car, or a battery pack sized for how long you will leave it. For the smallest radio footprint, flash the Headless build. It has no Wi-Fi access point. See [Full or Headless](Full-or-Headless).
2. **Movement alert.** It is on by default. Confirm it in System → Settings → **Sensors & power** → **Mesh alert**, or send `@AH01 VIBRATION_ON`.
3. **Scan on a bump.** Choose the recording the node starts when it moves. In the web UI, open System → Settings → **Sensors & power** → **Scan on vibration**. Over the mesh, send `@AH01 VIBSCAN_SET:1:8:300:600`. This runs a 300-second packet capture and then waits 600 seconds before it can run again.
4. **Check.** Send `@AH01 VIBSCAN_STATUS`. The node replies `VIBSCAN_STATUS: En:1 Mode:8 Dur:300s Cd:600s Pre:0`.

## Injects

| Time | Inject | What the node sends | Operator decision |
|---|---|---|---|
| T+0 | The red cell opens the door and shifts the node. | `AH01: VIBRATION: Movement detected at <time>`, with `GPS:<lat>,<lon>` when it has a fix | Is this you, a bump, or someone in the car? |
| T+0 | The bump starts the recording. | `AH01: PCAP_START: WIFI D=300` | Let it run, or send `STOP` |
| T+5 min | The recording ends. | `AH01: PCAP_DONE: F=<frames> B=<bytes> D=<dropped>` | Pull the capture now, or leave the node in place? |
| T+6 min | The red cell bumps the car again. | A new movement alert. No new recording until the 600-second wait ends | Is the wait too long or too short for this car? |

To stage it live, have the red cell tap or lift the node. Use only phones and devices that you own.

## Debrief

- How long after the first bump did the alert reach you?
- Did a bumpy road or a closing door set it off? If so, retune the sensor ([Vibration and tamper](Vibration-and-tamper)) or lengthen the wait.
- Was a packet capture the right recording? Device discovery (`1`) lists the phones and tags that were present instead.
- If the node is taken, should it erase itself? See [Secure wipe](Secure-wipe).

Read the results from the [Data tab](Web-UI-tour) or with `@AH01 SUMMARY`.

## Reference

The four values after `VIBSCAN_SET`:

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

- The node runs one scan per trigger.
- A bump does not interrupt a scan that is already running unless you turn on **Interrupt scheduled scans**.
- A bump starts no scan while Battery Saver is on. The movement alert still goes out.

See [Vibration and tamper](Vibration-and-tamper) for every setting.
