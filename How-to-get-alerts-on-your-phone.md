Get a node's alerts on your phone. The quickest way needs no server: a Meshtastic app on your channel shows every message the node sends (see [Alerts with no Command Center](#alerts-with-no-command-center)). The [Command Center](https://github.com/TheRealSirHaXalot/AntiHunter-Command-Control-PRO) adds real notifications: phone push, ntfy, Signal, Matrix, webhooks, Apple Home and Google Home, and email. Email works only for the ADS-B (aircraft position) and ACARS (aircraft message) alert rules today, not for node alerts.

## What you need

- A node with the mesh on, and its radio on your encrypted channel. See [Meshtastic radio setup](Meshtastic-radio-setup).
- For the Command Center route: the [Command Center](https://github.com/TheRealSirHaXalot/AntiHunter-Command-Control-PRO) running with a Meshtastic radio on its USB port (Config → **Serial Connection**), and an ADMIN account with two-factor authentication turned on (Account → **Security**). Only admins with two-factor on can change alert settings or send tests.

## 1. Choose which events notify

Open Alerts → **Remote alerts** → **Alert sources**. Each row has a **Notify** box and a **Critical** box. Notify sends a normal alert. Critical sends the alert with `CRITICAL:` at the start of the title, and ntfy gives it priority 5. Clear both boxes to send nothing for that row. Click **Save levels**. The same choice applies to every channel below.

Sentinel gives each detection a severity. ALERT means an attack. NOTICE means activity worth a look, and it never notifies. The table names the severity where it matters.

| Row (group) | What triggers it | Starts as |
|---|---|---|
| Each alert rule you made (**Alert rules**) | A target hit that matches the rule | Notify |
| **Wi-Fi attacks** (Attacks) | A Sentinel detection at ALERT level. Four types are NOTICE level and never notify: `RECON`, `KARMA_CAND`, `BEACON_FLOOD`, `PROBE_FLOOD_BEHAVE` | Notify |
| **Deauth / disassoc** (Attacks) | An `ATTACK: DEAUTH` or `ATTACK: DISASSOC` line from a deauth scan | Notify |
| **Tamper**, **Vibration**, **Erase**, **Mesh guard** (Node security) | The node reports tamper, movement, an erase, or an attack on your own mesh channel. Vibration, tamper, erase and mesh guard notify at ALERT level only | Notify |
| **Target detected** (Detections) | Any target scan hit | Off |
| **Drone** (Detections) | A new drone, a drone lost, or a Remote ID relay line. See [Drone overwatch](How-to-watch-for-drones) | Off |
| **Baseline anomaly** (Detections) | A new, returning, or changed device from a baseline scan | Off |
| **CSI motion** (Detections) | A `CSI_` detection at ALERT level | Off |
| **Node status** (Node security) | Heartbeat, startup, GPS, time-sync, battery-saver, setup, and scan-done lines | Off |
| **Linked MQTT sites** (Other sites) | An alert from another Command Center site | Notify |

The rows under **Data streams** (inventory, node telemetry, drone telemetry, command acknowledgements, command results, raw serial lines) go to webhooks only. They start off.

Alert rules match target hits by MAC, vendor prefix, network name, channel, and signal range. To make one, open Alerts → **DIGI node Alerts** and fill in **Rule name**, **Severity** (INFO, NOTICE, ALERT, or CRITICAL), **Match mode**, and the **Match criteria** boxes, then click **Create alert rule**. A rule shows up as its own row in **Alert sources**. **Alerts** → **Event log** lists past hits.

## 2. Add a channel

Everything below is on Alerts → **Remote alerts**. Click **Send test** on each one after you save it.

**Phone push** (the browser on your phone or computer)

1. Open the Command Center on the device over HTTPS, signed in. Device push needs a secure page and a browser that supports web push.
2. Alerts → **Remote alerts** → **Alerts on this device** → **Enable on this device**. Allow notifications when the browser asks.
3. Click **Send test**.

Admins see each registered device under **Phone push**, with **Remove**, **Send test to all devices**, and **Reset keys**. **Reset keys** signs every device out, and each one clicks **Enable on this device** again.

**ntfy**

1. Alerts → **Remote alerts** → **ntfy** → tick **Send alerts to ntfy**.
2. Enter **Topic URL**, such as `https://ntfy.example.com/ahcc-alerts`. It must start with `https://`, or `http://` to the same machine.
3. Enter **Access token (optional)** if the topic needs a login, then click **Save**.

**Signal**

1. Use a dedicated Signal number, not your own.
2. Alerts → **Remote alerts** → **Signal** → tick **Send alerts to Signal** → **Save**.
3. Click **Link Signal**. On the phone, open Signal → Settings → Linked devices → **+** and scan the code. If the card shows setup steps instead of **Link Signal**, run them on the Command Center computer first. [Remote Connections](https://github.com/TheRealSirHaXalot/AntiHunter-Command-Control-PRO/blob/feat/meshcore/docs/INTERNET-CONNECTIVITY.md) has the full steps.

The Command Center creates a private group named **AntiHunter Alerts** and sends alerts to it. Only admins can add members, send, or edit in that group.

**Matrix**

1. Alerts → **Remote alerts** → **Matrix** → tick **Send alerts to Matrix**.
2. Enter **Homeserver URL**, **Room ID** (starts with `!`), and **Bot access token**. The bot account must already be in the room.
3. Click **Save**.

**Webhooks** (Discord, Slack, IFTTT, Home Assistant, or your own URL)

1. Alerts → **Remote alerts** → **Webhooks** → **Create webhook**.
2. Pick a **Preset** (**Discord**, **Slack**, **IFTTT**, **Home Assistant / Apple Home**, or **Custom URL**), paste the address into **Destination URL**, and click **Create**.
3. Click **Test** on the row in **Registered webhooks**. **Edit** shows **Recent deliveries**.

**Secret (optional)** signs each request. The signature is an HMAC-SHA256 of the body (a hash keyed with your secret), sent in the `x-webhook-signature` header. Under **Advanced (TLS & client certificates)** you can turn off **Verify server certificates** and add **Client certificate (PEM)**, **Client private key (PEM)**, and **Custom CA bundle (optional)**. Every enabled webhook gets every row you ticked in **Alert sources**.

**Apple Home and Google Home**

The **Apple Home / Google Home** card shows AntiHunter as occupancy sensors, and sends no alert text. Tick **On**, pick a **Network**, click **Save**, then **Show pairing code** and scan it in the Home app. It needs a home hub. **Test** triggers the sensors.

**Email**

Config → **Mail Server**: tick **Enable outbound email** and fill in **SMTP Host**, **SMTP Port**, **Use TLS (secure connection)**, **Username**, **From Address**, and **Password**. Email goes out only for alert rules with **Email** on. Only **ADS-B & ACARS Alerts** rules have that box today. The **DIGI node Alerts** form has none, so node alerts cannot email yet.

## 3. Decide what the message contains

Phone push and Signal include GPS coordinates. ntfy, Matrix, and webhooks leave them out unless you tick **Include GPS coordinates in ntfy, Matrix and webhooks (not encrypted)** under **Alert sources** and click **Save levels**.

## Alerts with no Command Center

The node sends its alerts as ordinary text messages on your channel. Each one starts with the node ID, such as `AH01: ATTACK: DEAUTH ...` or `AH01: VIBRATION: Movement detected at ...`. Any Meshtastic app on that channel shows them, and so does the Meshtastic ATAK plugin or an MQTT gateway node. The [mesh command reference](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md) lists every alert format. Most Sentinel detectors send their alerts to the mesh by default. Change that on the node's Sentinel tab → **Mesh & thresholds** → **Send alerts over mesh**.

## Settings from environment variables

Each channel can also be preset on first start. The saved settings win after that.

| Channel | Variables |
|---|---|
| Phone push | `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT` (made automatically if unset) |
| ntfy | `NTFY_URL`, `NTFY_TOKEN` |
| Signal | `SIGNAL_NUMBER`, `SIGNAL_API_URL`, `SIGNAL_RECIPIENTS` |
| Matrix | `MATRIX_HOMESERVER_URL`, `MATRIX_ROOM_ID`, `MATRIX_ACCESS_TOKEN` |
| Email | `MAIL_ENABLED`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_SECURE`, `MAIL_USER`, `MAIL_PASS`, `MAIL_FROM` |

## If an alert does not arrive

- If **Send test** works and real alerts do not, check the row in **Alert sources**. Target hits, drones, baseline anomalies, CSI motion, and node status start off.
- If a Sentinel detection never notifies, check its type. `RECON`, `KARMA_CAND`, `BEACON_FLOOD`, and `PROBE_FLOOD_BEHAVE` never notify.
- If the phone push box does not appear, the page is not on HTTPS or the browser has no web push.
- If you see "Turn on two-factor authentication first", turn it on under Account → **Security**.
- If a channel fails, the Command Center sends a phone push that names the channel and the reason.

---

If something in this wiki did not work as described, the troubleshooting page lists the usual causes in the order you meet them.

← [Locate a device](How-to-locate-a-device) | **Part 10: Field exercises** | [Troubleshooting](Troubleshooting) →
