The node has a vibration sensor. When someone moves the node, it can send an alert over the mesh, start a scan on its own, or wipe its data.

## How it works

The sensor is a small switch on the board that reacts to a knock or a lift. Each reaction counts as one vibration, and the node acts on it in up to three ways. These are separate settings, and you can use any of them together. The node has no software sensitivity setting. The trimpot (a small adjustable screw) on the sensor module sets how hard a knock it needs. The [Operator's Guide](https://github.com/lukeswitz/AntiHunter/blob/main/docs/AntiHunter-Operators-Guide.pdf) §12.3 covers tuning it.

## Start

- **Web UI:** System → Settings → **Sensors & power**. **Mesh alert** and **Scan on vibration** are there.
- **Over mesh:** `@AH01 V1` turns the alert on, and `@AH01 VSS devices 5m cooldown 10m` turns the scan on. `@AH01 VQ` and `@AH01 VSQ` report the settings.

## Settings

| Setting | What it does | Default |
|---|---|---|
| **Mesh alert** | Sends `VIBRATION: Movement detected at <time>` to every radio on your channel. It sends at most one alert every 3 seconds. `@AH01 V0` turns it off | On |
| **Scan on vibration** | Runs one scan when the node is disturbed | Off |
| **Auto-erase** | Wipes the node's settings and SD files when it is moved. It needs an SD card and the erase key | Off |

## Scan on vibration

Pick the scan, how long it runs, and how long to wait before it can run again. `@AH01 VSS pcap 5m cooldown 10m` turns it on and runs a 5-minute packet capture, with a 10-minute cooldown. The node replies `VIBSCAN_ACK:OK En:1 Mode:8 Dur:300s Cd:600s Pre:0`.

| What you type | Meaning |
|---|---|
| scan | `devices`, `probes`, `random` (MAC tracer), `targets`, `drone`, `deauth`, `baseline`, or `pcap` (packet capture) |
| time | Scan length, such as `5m`. `forever` runs until `X`, except packet capture, which needs a length. Left out, 5 minutes |
| `cooldown` and a time | Time before it can trigger again, 5 seconds to 1 day. Left out, the node keeps the stored setting |
| `interrupt on` or `interrupt off` | `on` lets the vibration scan interrupt a [scheduled scan](Scheduled-scans). The interrupted scan resumes afterward if at least 10 seconds of it were left. `off` means a vibration during any running scan does not start a new one. Needs `cooldown` in the same line. Left out, the node keeps the stored setting |

`@AH01 VSS off` turns the scan off. A packet capture that a vibration starts is an automatic capture, held to the limits on [Packet capture](Packet-capture). Battery Saver stops scanning, so a vibration does not start a scan while it is on. See [Heartbeat and Battery Saver](Heartbeat-and-Battery-Saver).

See [Vehicle tripwire](How-to-leave-a-node-in-a-vehicle) for the full exercise.

## Auto-erase on tamper

Auto-erase wipes the node's settings and SD files if it is moved while auto-erase is on. It needs an SD card and the erase key, a password you set that authorizes every wipe. [Secure wipe](Secure-wipe) explains how to turn it on, its timers, and how many vibrations it needs.

## If a scan starts on its own too often

Raise the cooldown, so a bumpy ride or a breeze does not start a scan every few seconds. The cooldown sets how often the node acts. For a sensor that fires too often or never, tune the trimpot in place, on the real mount.

---

Part 6 covers attacks on the Wi-Fi networks near the node, starting with Sentinel.

← [CSI motion](CSI-motion) | **Part 5: Area monitoring** | [Sentinel](Sentinel) →
