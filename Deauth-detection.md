A deauthentication (deauth) frame tells a device to disconnect from its access point. This scan logs every deauth frame it hears and flags a flood, which is many deauth frames in a short time.

## How it works

A few deauth frames are normal. A burst of them aimed at one device, or at everyone on a network, is an attack. The node logs each deauth frame and raises an alert when it sees a burst.

The scan flags every broadcast deauth (one sent to every device), and 10 deauths to one device within 10 seconds. [Sentinel](Sentinel) adds its own rules: a burst of 12 deauths from one source to one device within 1 second, and a `DEAUTH_FLOOD` when one source sends 20 deauths within 10 seconds, with 150 ms or less between frames on average. The source is the sender address in the frame. An attacker can fake it, so treat it as a hint, not proof.

## Start

- **Web UI:** Scan tab → **Deauth Detection** → **Start Scan**.
- **Over mesh:** `@ALL DA 5m` listens for 5 minutes. `@ALL DA forever` runs until you send `@ALL X`. One scan runs at a time.

The scan hops the Wi-Fi channels in your channel list, 1 to 11 by default. See [Settings](Settings).

## Results

An alert goes over the mesh as `AH01: ATTACK: DEAUTH [BROADCAST] SRC:<mac> DST:<mac> RSSI:<n>dBm CH:<n> R:<reason>`. `[TARGETED]` replaces `[BROADCAST]` for a frame sent to one device, and `DISASSOC` replaces `DEAUTH` for a disassociation frame. With a GPS fix, the alert ends with the position. The Results tab shows the frames, and the Data tab keeps them under **Deauth attacks**. See [Data explorer](Data-explorer).

## Deauth detection and Sentinel

[Sentinel](Sentinel) runs deauth detection in the background along with its other detectors, and names the tool behind a deauth frame when it recognizes one. Run this scan on its own when you want to watch only for deauths, or when Sentinel is off.

## If it never alerts

Deauth frames are sent on the attacked network's channel. Make sure that channel is in your channel list. A single deauth to one device is not flagged. The alert needs 10 within 10 seconds, or a broadcast deauth.

---

An alert tells you an attack happened. To keep a record of the traffic itself, capture it to the SD card.

← [Sentinel](Sentinel) | **Part 6: Attack detection** | [Packet capture](Packet-capture) →
