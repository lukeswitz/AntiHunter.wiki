Sentinel is the node's attack detector. Turn it on when you want to know whether someone is attacking a Wi-Fi network near the node. It runs in the background while no other scan is running.

It reports deauth floods (frames that knock devices off a network), evil twins (a fake copy of a real network), handshake and PMKID capture (attempts to collect what is needed to crack a Wi-Fi password), beacon and probe floods, Wi-Fi interference, and disruption of your own mesh channel. It also finds nearby Meshtastic and MeshCore radios and lists the devices that join the node's own access point. It names the tool behind a deauth frame or forged beacon when it recognizes one.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/sentinel.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/sentinel-phone.png">
    <img width="880" alt="Sentinel tab, Overview" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/sentinel.png">
  </picture></a>
</p>

1. **Stop Sentinel** stops it. The eye icon above **Sentinel Analysis** hides addresses on screen.
2. **Sections** lists the detectors turned on (14 of 15 here), then **Attack response**, **Mesh & thresholds**, **Activity** and **Incidents** with its count. On a phone this is a menu.
3. **Radio** picks the channels. **Defend this AP** watches this node's channel. **Scan all channels** covers more, with gaps.
4. **This session** shows the count for each detector in this session.

## How it works

Sentinel listens on Wi-Fi and matches each frame against a set of detectors. Each detector looks for one attack pattern, such as a burst of deauth frames from one source, or two access points claiming the same network name on different channels. A detection goes to the incident log on SD and, for most detectors, to the mesh. The serial console and the log record what triggered it. A mesh line also needs the **Mesh** switch on (System tab → **Settings** → **Node & mesh** → **Mesh radio** → **Mesh**) and Sentinel running. The switches under Sentinel tab → **Mesh & thresholds** turn off the mesh line of each detector they list.

The detectors are grouped. You turn a whole group on or off with one command.

| Group | Detectors |
|---|---|
| **DoS** | SAE (WPA3 handshake) DoS, association-sleep |
| **Rogue AP** | Evil twin, OWE (open Wi-Fi encryption) abuse, Karma / MANA |
| **Recon** | PMKID harvest, probe flood, forced handshake, Pwnagotchi |
| **Physical** | FragAttacks, two-channel twin, Wi-Fi Interference, Interference Baseline |
| **Mesh** | Mesh channel disruption (self-spoof, channel flood, command audit) |
| **Mesh Radios** | Meshtastic and MeshCore radios |

Deauth flood, deauth forge, beacon flood, and auth flood run alongside these.

## Tool attribution

For a deauth frame, Sentinel names the tool it recognizes: **Marauder** and a Michael attack on TKIP (the older WPA encryption) by their frame fingerprint, and **MDK4**, an **ESP Deauther**, **aireplay-ng**, and **bettercap** by their behavior. For a forged beacon, it names the pattern, such as a Karma or Bruce beacon. For a PMKID capture attempt, it names **hcxdumptool** by its handshake replay counter.

- **Confirmed on hardware:** deauth flood, deauth forge, AP-targeted deauth, beacon flood, auth flood, assoc-sleep, SAE DoS, karma, evil twin, probe flood, forced handshake, Meshtastic radios.
- **Experimental:** OWE abuse, PMKID harvest, FragAttacks, two-channel twin, Wi-Fi Interference, Interference Baseline, mesh disruption, MeshCore radios.
- **Tested against:** airgeddon, aireplay-ng, bettercap, wifite, mdk4, angryoxide, eaphammer, hostapd-mana, wifipumpkin3, hcxdumptool, and common ESP32 attack firmware.

Sentinel finds a Pwnagotchi by its advertisement and logs it. A sighting counts toward the **Deauth** and **PMKID** totals, not a counter of its own, and appears in the Recon card.

## Start

- **Web UI:** Sentinel tab → **Start Sentinel**.
- **Over mesh:** `@ALL SENTINEL_ON`. `@ALL SENTINEL_OFF` stops it.

| Command | What it does |
|---|---|
| `@ALL SE1` / `SE0` | Starts or stops Sentinel |
| `@ALL SEB on` | Starts Sentinel at every power-on. An explicit stop clears this until you set it again |
| `@ALL SEM scan` | Watches all channels. `defend` watches only the node's own channel. After a reboot a Full node always starts in `defend`, because hopping channels would break its own access point. A Headless node starts in the mode it last had, which is `scan` until you change it |
| `@ALL GR recon on` | Turns a detector group on or off: `dos` (DoS), `rogue` (Rogue AP), `recon` (Recon), `physical` (Physical), `mesh` (Mesh), `devices` (Mesh Radios), or `all` |
| `@AH01 DC {"meshradio":true}` | Changes one detector setting |
| `@AH01 SEQ` | Reports `en=1` when you switched Sentinel on and `run=1` when the detectors are running now. A scan pauses the detectors, so `run` can be `0` while `en` stays `1` |

`SENTINEL_MODE` replies `SENTINEL_MODE_ACK:FAIL` for any value other than `scan` or `defend`.

### Reading and clearing results over the mesh

Two of these commands answer with a length and print the data on the node's USB serial port, because the data is too long for a mesh message. `DETECT_COUNTS` answers on the mesh.

| Command | What it does |
|---|---|
| `@AH01 DCN` | Reports the tracker counts. `karmaCand` and `karmaConf` are the Karma candidates and confirmed ones, `pwna` the Pwnagotchi, `meshradio` the mesh radios, `tsf` the access points seen on two channels, `pg` the probe graph entries, `tof` the peers tracked for mesh link timing, `hunts` the attacker hunts, `hshk` the handshakes, `peers` the mesh peers, and `arPending` a waiting [attack response](Attack-response) |
| `@AH01 DCG` | Prints every detector setting on USB serial |
| `@AH01 IN 50` | Prints the most recent incidents on USB serial. The number is 1 to 200, and the default is 20 |
| `@AH01 INX` | Deletes the incident log |
| `@AH01 DCX` | Clears all detector state and deletes the detector logs on the SD card, including the incident log |

## Clearing results

On the Sentinel tab, **Clear Session** marks the current line count of each detector log on the SD card, so the page counts only what happens after the mark. It keeps the logs. **Clear All State** clears the detector state and deletes the detector logs on the SD card, the same as `DETECT_CLEAR`.

## Activity cards

Three cards on the Sentinel tab show what the node is seeing right now:

- **AP Clients** lists the devices that have joined this node's Wi-Fi access point, with how many times each one connected.
- **Mesh Radios Nearby** lists the Meshtastic and MeshCore radios the node hears. A radio you mark as known never raises an alert and shows **(known)** after its type.
- **Mesh Commands** lists every command seen on your own Meshtastic channel, with the radio that sent it. The node logs the source instead of alerting, because a command on a shared channel cannot be told apart from a real one.

### Marking a radio as known

The radios attached to your nodes are skipped without any setup. Each node learns a peer's radio name from the peer's mesh messages and tells the peer its own radio name with `FLEET_RADIO`. A node keeps what it learned across reboots. Other radios of yours still show up in **Mesh Radios Nearby**, and so does a node's own radio when it runs with no peer. Mark those known so they stop raising alerts. Set the prefix of your node's own radio name with `@AH01 SRS Meshtastic`. The prefix is 1 to 12 characters.

| Command | Long name | What it does |
|---|---|---|
| `@AH01 RKA AA:BB:CC:DD:EE:FF meshtastic MyRadio` | `RADIO_KNOWN_ADD` | Adds a radio to the known list, by MAC, type, and an optional name |
| `@AH01 RKD AA:BB:CC:DD:EE:FF` | `RADIO_KNOWN_DEL` | Removes one radio |
| `@AH01 RKX` | `RADIO_KNOWN_CLEAR` | Clears the known list |

An unknown radio raises the alert `RADIO_DETECTED:<Meshtastic|MeshCore>:<mac>:<rssi>:<name>` on the mesh, at most once every 10 minutes for each radio. On a Full node, `/api/meshradio` lists the radios. A radio with a fixed address is matched by its MAC. A radio that rotates its address is matched by its type and advertised name. The list holds up to 64 radios.

## Options that are off until you turn them on

- **Attack response** triangulates, captures packets, or starts a scan after a confirmed attack. See [Attack response](Attack-response).
- **Karma bait** sends one probe request every 8 seconds to lure fake access points. It is the only detector that transmits. Each probe uses a new random source address and a new random network name of 8 to 16 characters, so a probe does not carry the node ID or the node's own address.
- **Meshtastic / MeshCore** detection adds a Bluetooth scan. It skips the radios of your nodes. Mark any other radio of yours known.
- **Interference Baseline** alerts when a busy channel suddenly goes silent in `defend` mode. Turn it on with `@AH01 DC {"jam_baseline":true}`. The alert is `JAMMING_BASELINE:<ch>:silence:<fps>`, where `fps` is the channel's usual number of frames per second.

**Wi-Fi Interference** is on by default. It alerts when a channel's noise level jumps. The alert is `JAMMING:<ch>:noise_rise:<db>`, where `db` is how far the noise level rose above the level the node learned. It watches channels 1 to 13. The rise that raises an alert is 8 dB by default. Change it with `DETECT_CFG:{"jam_nf_db":10}`. The command takes 1 to 255 dB, and the web UI takes 3 to 30. If you move the node, turn it off and on so it relearns the noise level.

## If Sentinel alerts on your own gear

Full nodes announce their access point MAC to the other nodes with `FLEET_AP`, 12 to 15 seconds after boot and every 3 hours. They also announce it when they hear a new node or a changed MAC address from a known node, once 30 seconds have passed since their last announcement. Each send waits a random 2 to 5 seconds, so nodes that start together do not send at the same moment. A second Full node on the same network name is therefore not reported as an evil twin. A new access point with your network name is reported only after the node has seen it for 60 seconds.

If your node uses the default network name, it logs an encrypted access point with that name once every 30 minutes and sends no alert. This covers another AntiHunter node that shares no mesh channel with yours. An open access point with that name still alerts. To get alerts for encrypted copies too, set your own network name.

Mark radios that are not attached to a node as known (above). The [allowlist](Target-scan) keeps your own devices out of scan results, baseline alerts, and mesh radio alerts. It does not change evil twin alerts.

In `defend` mode on a busy channel, the Interference Baseline can fire when the channel goes quiet. Turn it off if that is normal for your site.

## Reference

The [mesh command reference](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md) lists every Sentinel command, detector setting, and alert.

---

The next page covers the separate scan that watches only for deauth frames, for when Sentinel is off.

← [Vibration and tamper](Vibration-and-tamper) | **Part 6: Attack detection** | [Deauth detection](Deauth-detection) →
