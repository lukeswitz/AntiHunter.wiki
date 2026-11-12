Deauth frames knock devices off Wi-Fi. This scan logs every deauth frame it hears and flags a flood.

## How it works

A deauthentication frame tells a device to disconnect from its access point. A few are normal. A burst of them aimed at one device, or at everyone on a network, is an attack. The node logs each deauth frame and raises an alert when it sees a burst.

The scan flags every broadcast deauth, and 10 deauths to one device within 10 seconds. [Sentinel](Sentinel) adds its own rules: a burst of 12 deauths from one source to one device within 1 second, and a `DEAUTH_FLOOD` when one source sends 20 deauths within 10 seconds with a mean gap of 150 ms or less. An attacker can fake the source address, so treat it as a hint, not proof.

## Start

- **Web UI:** Scan tab → **Deauth Detection** → **Start Scan**.
- **Over mesh:** `@ALL DEAUTH_START:300` listens for 300 seconds.

## Deauth detection and Sentinel

[Sentinel](Sentinel) runs deauth detection in the background along with its other detectors, and names the tool behind a deauth frame when it recognizes one. Run this scan on its own when you want to watch only for deauths, or when Sentinel is off.

## If it never alerts

Deauth frames are sent on the attacked network's channel. Make sure the node is watching that channel. A single deauth to one device is not flagged. The alert needs 10 within 10 seconds, or a broadcast deauth.
