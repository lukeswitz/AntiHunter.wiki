Attack response makes the node act on its own after [Sentinel](Sentinel) confirms an attack. It is off until you turn it on.

## How it works

When Sentinel confirms an attack, attack response can start one or more follow-up actions automatically: triangulate the attacker, capture packets, or run a scan. You choose which actions run and how long each one lasts.

## What it can do

| Action | What it does |
|---|---|
| Triangulate | Starts a triangulation hunt on the attacker's address |
| Packet capture | Captures Wi-Fi traffic to SD |
| Device scan | Runs a device discovery scan |
| Probe scan | Runs a probe request scan |
| Drone scan | Runs a drone detection scan |

Each action has its own length, which you set. Turn the actions on under the Sentinel tab → **Attack response**.

| Action | Default length | Web UI range |
|---|---|---|
| Triangulate attacker | 60 s | 10 to 3600 s |
| Packet capture to SD | 120 s | 10 to 3600 s |
| Device discovery | 60 s | 10 to 3600 s |
| Probe requests | 60 s | 10 to 3600 s |
| Drone RID | 60 s | 10 to 3600 s |

## How the actions run

The node needs the attacker's address to act, and it acts on one attacker at most once per hunt cooldown, which is 60 seconds by default. Triangulation starts right away, unless a triangulation is already running. The packet capture, device scan, probe scan, and drone scan wait until the radio is free, then run one after another in that order. A response that has not started 15 minutes after the attack is dropped.

Turn on **Interrupt scheduled scans** to let a pending response stop a running scheduled scan, so it can start. The interrupted scan resumes afterward if at least 10 seconds of it were left. A scan you started yourself is not interrupted. **Pending response** shows what is still waiting, and **Cancel pending** drops it. A STOP command, from the web UI or the mesh, also cancels a pending response.

A Headless node has no web UI. Name the actions you want in one command:

```
@AH01 DC {"attack_resp":"pcap,device-scan","ar_secs_pcap":300}
```

The names are `pcap`, `device-scan`, `probe-scan`, `drone-detection`, and `interrupt` for interrupting scheduled scans. `none` turns them all off. `ar_secs_pcap`, `ar_secs_device`, `ar_secs_probe`, `ar_secs_drone`, and `ar_secs_trilat` set each length in seconds, and `hunt_cooldown_ms` sets the cooldown. Triangulation has its own switch, `ATTACKER_TRILAT`, below.

The packet capture an attack response starts is an automatic capture, and it is held to the budget and free-space limits on [Packet capture](Packet-capture).

## Turn triangulation on or off over the mesh

The triangulation action has its own mesh command. `@ALL ATTACKER_TRILAT:1` turns it on and `@ALL ATTACKER_TRILAT:0` turns it off. `on` and `off` work as well. The node replies `ATTACKER_TRILAT_ACK:ON` or `:OFF`, and replies `:INVALID` for any other value without changing the setting. `@AH01 ATTACKER_TRILAT_STATUS` reports the setting.

## If it does not fire

Attack response runs only after Sentinel confirms an attack, so Sentinel must be on and the detector for that attack must be enabled. An action that is turned off does not run. Check the incident log to confirm the attack was confirmed, not just seen.

---

Part 7 covers leaving a node to work without you: scans that start on a timer, the clock they depend on, and making the battery last.

← [Packet capture](Packet-capture) | **Part 6: Attack detection** | [Scheduled scans](Scheduled-scans) →
