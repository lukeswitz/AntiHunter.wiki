**Exercise: overnight watch.** A site sits empty after hours. The node learns who belongs there by day, then reports every newcomer, every return, and every attack until morning.

| | |
|---|---|
| Players | **Operator:** sets up the node and reads the morning report. **Red cell:** walks onto the site after dark carrying a phone or Bluetooth tag they own. |
| Kit | One node with an SD card, and a spot with a view of the area |
| Time | One night, plus 30 minutes to debrief |

This page follows the [field exercise](Field-exercises) layout.

## Objectives

1. The node learns the site's normal devices while the site is in its daytime state.
2. The red cell's phone is reported as new overnight.
3. In the morning, the operator can list who came and went.

## Setup

1. **Learn the baseline.** Start a [baseline anomaly](Baseline-anomaly) scan before people leave for the day, so learning ends while the site is normal:

   ```
   @ALL BLS forever
   ```

   `forever` means no time limit. The node learns for the length of the **Baseline** setting (5, 10 or 15 minutes, 5 by default, on the Scan tab under **Baseline Anomaly Sniffer**), then monitors until you stop it. `@ALL BLS 10m` monitors for only 10 minutes after learning.
2. **Turn on Sentinel.** `@ALL SE1` starts [Sentinel](Sentinel), which reports Wi-Fi attacks in the background while the baseline runs. Mark your own Meshtastic radios as known first, so they raise no alerts.
3. **Movement.** If someone could reach the node, turn on the [movement alert](Vibration-and-tamper) and a scan on a bump:

   ```
   @AH01 V1
   @AH01 VSS devices 5m cooldown 10m
   ```
4. **Power.** On battery, Battery Saver stops scanning between heartbeats. Leave it off for a continuous watch.

## Injects

| Time | Inject | What the node sends | Operator decision |
|---|---|---|---|
| 18:00 | Learning ends and monitoring starts. | Nothing until something changes | Did learning finish before the site emptied? |
| 23:00 | The red cell walks up to the node. | `AH01: ANOMALY-NEW: <WiFi\|BLE> <mac> RSSI:<n>` | Is this a known late worker, or a stranger? |
| 23:10 | The red cell walks away for 3 minutes, then comes back. | `ANOMALY-RETURN: ... RSSI:<n>dBm` | A return visit is a pattern. Add the MAC to your watchlist? |
| 23:30 | The red cell paces toward and away from the node, again and again. | After the third large swing in signal: `ANOMALY-RSSI: ... Old:<n>dBm New:<n>dBm Delta:<n>dBm` | Is the device circling something you care about? |
| 02:00 | Tabletop only: someone attacks the site's Wi-Fi. | A Sentinel line, such as `AH01: DEAUTH_FLOOD:<src>:<count>:<rssi>` | Who do you call, and what do you capture? |

With the default settings, the node ignores signals weaker than -60 dBm, so the red cell must come close. A device counts as gone after 2 minutes of silence, and counts as a return if it comes back within the next 5 minutes. A swing is a change of 20 dB or more. Change these under the [baseline anomaly](Baseline-anomaly) settings.

## Debrief

Pull the results from the [Data tab](Web-UI-tour), or send `@AH01 SUMMARY`. The baseline shows who appeared overnight, and the incident log shows any attacks.

- Was the red cell's phone reported? If not, was learning still running when they arrived?
- Which alerts were your own devices? Add them to the allow list (Scan tab → **Target Scan** → **Allow list**).
- Would a second node have covered a blind side?

A baseline survives a reboot when the node has an SD card, so a short power cut does not lose it. To erase the node if it is taken, turn on auto-erase on tamper. See [Secure wipe](Secure-wipe).

---

The next exercise uses Sentinel and attack response to defend a Wi-Fi network.

← [Vehicle tripwire](How-to-leave-a-node-in-a-vehicle) | **Part 10: Field exercises** | [Defend your Wi-Fi](How-to-protect-your-wifi) →
