**Exercise: defend your Wi-Fi.** Someone is working on your network from the parking lot. [Sentinel](Sentinel) spots the attack, names the tool if it knows it, records the attacker, and tells your phone.

| | |
|---|---|
| Players | **Operator:** runs Sentinel and makes the calls. **Facilitator:** reads the injects aloud. Attack injects are tabletop only. |
| Kit | A node with its radio on your mesh channel ([Meshtastic radio setup](Meshtastic-radio-setup)). An SD card for captures. Three or more nodes with GPS to locate the attacker ([Multi-node perimeter](How-to-run-several-nodes)) |
| Time | 60 minutes |

Use it only on networks you own or have permission to monitor. See the [legal disclaimer](https://github.com/lukeswitz/AntiHunter/blob/main/README.md#legal-disclaimer).

This page follows the [field exercise](Field-exercises) layout.

## Objectives

1. Sentinel runs with no false alarms from your own gear.
2. A confirmed attack starts a capture and a hunt for the attacker on its own.
3. The alert reaches the operator's phone.

Steps 1 to 6 set this up. The injects and debrief follow.

## 1. Start Sentinel

- **Web UI:** Sentinel tab → **Start Sentinel**.
- **Over mesh:** `@AH01 SE1`. The node replies `SENTINEL_ACK:ON`, followed by `run=` and 0 or 1.

To start Sentinel at every power-on, send `@AH01 SEB on`. To check it, send `@AH01 SEQ`. `en=1` means you switched it on. `run=1` means the detectors are running now.

## 2. Choose how it listens

Sentinel tab → **Overview** → **Listening** → **Radio**:

| Choice | What it does |
|---|---|
| **Defend this AP** | Stays on the channel of the node's own access point. |
| **Scan all channels** | Hops across channels, so it covers more but with gaps. |

Over the mesh, `@AH01 SEM defend` or `@AH01 SEM scan`. After a reboot a Full node always starts in `defend`. A Headless node starts in the mode it last had.

## 3. Pick the detectors

Sentinel tab → **Detectors**. Turn a group on or off with its button: **DoS**, **Rogue AP**, **Recon**, **Physical**, **Mesh**, or **Mesh Radios**. **All On**, **All Off**, and **Quiet** are presets. Over the mesh, `@AH01 GR recon off`. The [Sentinel](Sentinel) page lists what each group detects.

## 4. Cut false alarms from your own gear

**Your other nodes.** Sentinel does not alert on a second Full node on your network name, and it skips the radios of your other nodes. [Sentinel](Sentinel) explains the details.

**Your own radios.** An unknown Meshtastic or MeshCore radio raises a `RADIO_DETECTED` alert. Mark each of yours as known, by its MAC address and type:

```
@AH01 RKA AA:BB:CC:DD:EE:FF meshtastic MyRadio
```

Sentinel tab → **Detectors** → **Mesh Radios Nearby** shows `(known)` after the type of each known radio. [Sentinel](Sentinel) explains how each known radio is matched and lists the commands that add, remove, and clear them.

**Your own devices.** Scan tab → **Target Scan** → **Allow list**. Enter one full MAC address or one three-byte prefix per line, such as `AA:BB:CC:DD:EE:FF` or `AA:BB:CC`, then save. The allow list applies to target scans, baseline anomaly, and mesh radio detection. The other Sentinel detectors do not use it.

**Your network name.** A node on the default network name logs an encrypted access point with that name once every 30 minutes and sends no `SELF_CLONE` alert for it. To get those alerts, set your own name under System tab → **Settings** → **Access point** → **Network name (SSID)**.

**A detector that fires too often.** Raise its threshold, or turn it off with `DETECT_CFG`. Thresholds are on the Sentinel tab → **Mesh & thresholds**.

| Setting | What raises the alert | Default |
|---|---|---|
| `jam_nf_db` | A channel's noise floor rises this many dB above its learned level, 1 to 255 (web UI 3 to 30) | 8 |
| `probe_single_thresh` | Probe requests from one device in 5 seconds | 60 |
| `deauth_targeted_thresh` | Deauth frames at one client | 10 |

```
@AH01 DC {"jam_nf_db":10}
@AH01 DC {"jam":false}
```

The node replies `DETECT_CFG_ACK:OK`. A switch is on for `true` or `1` and off for anything else.

## 5. Turn on attack response

Attack response is off until you turn it on. After Sentinel confirms an attack, it runs the actions you tick under Sentinel tab → **Attack response**. [Attack response](Attack-response) lists the actions, their lengths, and their limits.

A node with no web UI takes the same settings over the mesh with `DETECT_CFG`. [Attack response](Attack-response) lists the action names. Triangulation has its own switch:

```
@AH01 DC {"attack_resp":"pcap,device-scan","ar_secs_pcap":300}
@AH01 AT on
```

The first line runs a 300-second capture and a device discovery after each confirmed attack. The second turns on locating the attacker. See [Attack response](Attack-response) and [Packet capture](Packet-capture).

## 6. Get the alert on your phone

Sentinel logs each detection on the SD card. Most detectors also send it to the mesh as a line such as `AH01: DEAUTH_FLOOD:<src>:<count>:<rssi>`. Any Meshtastic app on your channel shows it. Through the Command Center, **Wi-Fi attacks** and **Deauth / disassoc** notify by default. Four detection types never notify: `RECON`, `KARMA_CAND`, `BEACON_FLOOD`, and `PROBE_FLOOD_BEHAVE`. Set up the channels in [Get alerts on your phone](How-to-get-alerts-on-your-phone).

## Injects

| Time | Inject | What the node sends | Operator decision |
|---|---|---|---|
| T+0 | Live: a teammate powers on a Meshtastic radio that you have not marked as known. | `AH01: RADIO_DETECTED:Meshtastic:<mac>:<rssi>:<name>` | Yours, a neighbor's, or someone listening to your mesh? Mark yours with `RADIO_KNOWN_ADD`. |
| T+10 min | Tabletop: clients drop off the network, one after another. | `AH01: DEAUTH_FLOOD:<src>:<count>:<rssi>` | Attack response starts a capture. Do you also start a hunt? |
| T+12 min | Tabletop: the same source turns out to be a known attack tool. | `AH01: DEAUTH_FORGE:<src>:<tool>:<rssi>`, where `<tool>` is a name such as `MARAUDER` or `MDK4` | What does the tool tell you about the person using it? |
| T+15 min | Tabletop: a second access point appears with your network name. | `AH01: EVILTWIN:<bssid>:SELF_CLONE:<rssi>:<ssid>` | Warn your users not to join it. Where is it? |
| T+20 min | Tabletop: a handshake capture is seen against your access point. | `AH01: HSHK:<bssid>:<sta>:<msg>:<replay>:<rssi>` | Is it time to change the Wi-Fi password? |

The [Sentinel](Sentinel) page lists every alert label.

## Debrief

- Which alerts came from your own gear? Add them to the known radios or the allow list (step 4).
- Did attack response start the capture and the hunt? Check Sentinel tab → **Incidents**.
- How long did the alert take to reach the operator's phone?

If Sentinel stays quiet:

- If `SENTINEL_STATUS` shows `en=0`, send `SENTINEL_ON`.
- If the attack type you expect never appears, check that its group is on under Sentinel tab → **Detectors**. Attack response runs only for a confirmed attack, so also check Sentinel tab → **Incidents**.
- If an attack response does nothing, check that its action has a tick, the attacker's MAC was known, and (for packet capture) an SD card is in the node. `PCAP_ACK:NOSD` means there is no card.
- If it alerts on a Meshtastic radio that is yours, add it with `RADIO_KNOWN_ADD`.

---

In the next exercise, your nodes read the Remote ID that a drone broadcasts.

← [Overnight watch](How-to-watch-a-site-overnight) | **Part 10: Field exercises** | [Drone overwatch](How-to-watch-for-drones) →
