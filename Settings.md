Settings control how a node scans, talks to the mesh, and uses power. They are under the System tab in the web UI. Feature settings are on each feature's page.

## Where each setting lives

| System tab → Settings section | What it holds |
|---|---|
| **Scanning** | Scan presets, signal filter, channels, RF environment, and the Wi-Fi band on a C5 |
| **Node & mesh** | Node ID, mesh on or off, MeshCore radio, heartbeat, repeat filter |
| **Access point** | The node's own Wi-Fi network and the web login |
| **Sensors & power** | Vibration alert and scan, Battery Saver |
| **Storage** | SD card status and repair |
| **Appearance** | Theme and color palette |
| **Danger zone** | Erase key, wipe, auto-erase, factory reset |

## Scan presets

A preset sets how long the node listens on each channel and how often it scans. Pick one under System → Settings → **Scanning**.

| Preset | Time per channel | Wi-Fi scan every | Bluetooth scan every | Signal floor |
|---|---|---|---|---|
| Relaxed | 300 ms | 5 s | 6 s | −80 dBm |
| Balanced (default) | 160 ms | 3 s | 4 s | −95 dBm |
| Aggressive | 110 ms | 1.5 s | 2 s | −100 dBm |

Relaxed saves power and misses brief signals. Aggressive hears more and uses more power.

## Signal filter and channels

- **Signal filter:** the node ignores devices weaker than this. Default −95 dBm. Change it in the web UI, or with `@ALL CONFIG_RSSI:-80`.
- **Channels:** which Wi-Fi channels a hopping scan uses. Default 1 to 11. Change them with `@ALL CONFIG_CHANNELS:1,6,11`.
- **RF environment:** how fast the node expects a signal to fade with distance, used by [triangulation](Triangulation).
- **Wi-Fi band (C5 only):** `0` for 2.4 GHz, `1` for 5 GHz, `2` for both. Set it in the web UI, or with `@AH01 CONFIG_BAND:2`. See [DIGI C5](DIGI-C5).

## Node and mesh settings

- **Node ID:** 2 to 5 letters or digits. The node starts every message it sends with it. Set it under **Node & mesh**, or with `@AH41 CONFIG_NODEID:AH02`.
- **Mesh:** turns the link to the radio on or off. Fleet commands and the heartbeat need it on.
- **MeshCore radio (Beta and C5):** turn it on when the node's radio runs MeshCore, and off for Meshtastic. See [MeshCore radio setup](MeshCore-radio-setup).
- **Heartbeat:** the node sends a periodic status to the mesh. Set the interval or turn it off under **Node & mesh**, or with `@AH01 HB_OFF`, `@AH01 HB_ON`, and `@AH01 HB_INTERVAL:10`. The heartbeat is off by default. The interval is 1 to 60 minutes, and the default is 30. See [Heartbeat and Battery Saver](Heartbeat-and-Battery-Saver).
- **Cross-scan dedup:** the node does not resend a device it sent in the last 5 minutes. Change it with `@ALL CONFIG_DEDUP_TTL:<seconds>` (0 to 3600). Alerts are always sent.
- **Session dedup:** when you turn it on with `@ALL CONFIG_SESSION_DEDUP:1`, the node sends each device once and does not send it again until you clear its memory, however much time passes. It is off by default, and it needs the cross-scan dedup time to be above 0. `@ALL CONFIG_SESSION_DEDUP:0` turns it off.
- **Clear the dedup memory:** `@ALL MESH_DEDUP_CLEAR` empties the list of devices the node has sent, so it reports known devices again.
- **Cancel queued messages:** `@ALL MESH_TX_CANCEL` drops the messages waiting to be sent, except triangulation messages. A running scan continues. The node replies `MESH_TX_CANCEL_ACK:EMPTY` if nothing is queued.

## Clearing saved data

These commands delete what the node has learned. Each one works on one node, so send it to a node ID.

| Command | What it deletes | Reply |
|---|---|---|
| `@AH01 DEVICE_DB_CLEAR` | The device database, in memory and on the SD card | `DEVICE_DB_CLEAR_ACK:OK` |
| `@AH01 PROBE_DB_CLEAR` | The probe database, in memory and on the SD card | `PROBE_DB_CLEAR_ACK:OK` |
| `@AH01 BASELINE_RESET` | The learned [baseline](Baseline-anomaly), in memory and on the SD card | `BASELINE_RESET_ACK:OK`, or `:BUSY` while a scan runs |
| `@AH01 RANDOMIZATION_RESET` | The devices the [MAC tracer](Randomized-MAC-tracer) follows | `RANDOMIZATION_RESET_ACK:OK`, or `:BUSY` while a scan runs |
| `@AH01 DETECT_CLEAR` | The [Sentinel](Sentinel) state and detector logs | `DETECT_CLEAR_ACK:OK` |

In the web UI, the Data tab has a **Clear dataset** button for each dataset, and **Clear all data** for every dataset at once. See [Data explorer](Data-explorer). The Scan tab has **Reset** for the baseline.

## Access point and web login

The access point is the node's own Wi-Fi network, on the Full build. Change it under **Access point** and press **Save Wi-Fi settings**. Every save restarts the node after 3 seconds.

| Setting | What it does | Default |
|---|---|---|
| **Network name** | The name of the network, 1 to 32 characters | `Antihunter` |
| **Password** | 8 to 63 characters | `antihunt3r123` |
| **Security** | WPA2/WPA3, or WPA2 only for older devices | WPA2/WPA3 |
| **Hidden network** | Stops the node broadcasting its network name. You then type the name by hand to connect | Off |
| **Joinable during scans** | Lets a phone join while a scan runs. Scans return to the access point's channel between channels and hear less | On |
| **Require login** | Asks for a user name and password on the web UI | Off |
| **New web password** | 8 to 63 characters, no `:`. The user name is `admin` | The network password |

Changing the web password needs the current one. Five wrong passwords lock changes for 10 minutes. A hidden network makes your phone or laptop send the name in its probe requests wherever it goes. See [First setup](First-setup).

## Storage

**Storage** shows the SD card's status and can repair it. See [Troubleshooting](Troubleshooting#the-sd-card-will-not-mount).

## Danger zone

**Danger zone** holds the erase key, **Wipe now**, auto-erase and factory reset. See [Secure wipe](Secure-wipe).

## Battery Saver

Battery Saver stops scanning and sends only a heartbeat. It pauses Sentinel, turns off Bluetooth, and lowers the CPU clock from 240 MHz to 80 MHz. Turn it on under **Sensors & power**, or with `@AH01 BATTERY_SAVER_START:10` for a 10-minute heartbeat. The heartbeat is 1 to 30 minutes, and the default is 5. `@AH01 BATTERY_SAVER_STOP` returns the node to normal operation, restores the clock, and resumes Sentinel. `@AH01 BATTERY_SAVER_STATUS` reports the state.

## Reference

The [mesh command reference](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md) lists every config command.
