Use the baseline anomaly scan when you need to know what changed at a site since the scan learned it. The node learns which devices are normally around, then reports devices that are new, gone, returning, or moving closer or away. A device is gone when the node has not seen it for the **Marked Absent** time. It is returning when it shows up again within the **Seen Reappear** time. Both settings are in the table below.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/baseline.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/baseline-phone.png">
    <img width="880" alt="Baseline anomaly results" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/baseline.png">
  </picture></a>
</p>

1. **Phase** shows whether the scan is learning or monitoring, with the device counts and anomalies so far.
2. **Anomaly counts** show the new, returned and moved devices.
3. **Events** lists each anomaly with its device, radio, class or vendor, signal and the change.

## How it works

The scan learns first: for a set time it records every device it hears as the baseline, except devices weaker than the **RSSI** (signal strength) setting and devices on the [allow list](Target-scan#allowlist). It then monitors and flags anything that does not fit the baseline. With an SD card, the baseline survives a reboot.

## Start

- **Web UI:** Scan tab → **Baseline Anomaly Sniffer** → pick the learning time → **Start Scan**.
- **Over mesh:** `@ALL BLS 5m` monitors for 5 minutes after the learning phase. The time sets the monitor time, not the learning time; learning runs for the **Baseline** setting (5, 10, or 15 minutes). `@ALL BLS forever` monitors until you stop it. `@ALL BLQ` reports progress, and `@ALL X` ends the scan. One scan runs at a time.

Alerts go over the mesh as `ANOMALY-NEW`, `ANOMALY-RETURN` and `ANOMALY-RSSI` lines. They show on the Results tab. The Data tab shows the baseline's device count and settings under **Baseline Stats**. See [Data explorer](Data-explorer).

## Triangulate new devices

With **Triangulate new devices** on, the node hunts each new device it finds. It sends `ANOMALY-TRILAT: <mac> <secs>s` over the mesh, pauses monitoring, and runs a [triangulation](Triangulation) on the device with every other node. When the triangulation ends, the node goes back to monitoring with the same baseline, without learning again. Devices on the [allow list](Target-scan#allowlist) are never hunted. If several new devices show up at once, the node hunts them one after another, up to 16 waiting.

Other nodes running a baseline with this setting on also join the hunt and go back to monitoring afterwards. `@ALL X` cancels the hunts still waiting and the return to monitoring. `@AH01 TX` ends the running triangulation early.

- **Web UI:** Scan tab → **Baseline Anomaly Sniffer** → tick **Triangulate new devices** and set **Triangulate for (s)**. The setting saves when you change it.
- **Over mesh:** `@AH01 BLT on` turns it on, `@AH01 BLT on 90s` also sets the time, `@AH01 BLT off` turns it off, and `@AH01 BLT` reports it. The node replies `BASELINE_TRILAT_ACK:ON:<secs>`, `:OFF` or `:INVALID`, and `BASELINE_TRILAT_STATUS: ON 60s` to a status request.

A triangulation needs three or more nodes with a GPS fix for a position. See [Triangulation](Triangulation).

Once learning ends, the **Compare from now** button (or `@ALL BASELINE_WATCH`) splits the results at the moment you press it. Devices heard only after are **New**, devices heard only before are **Gone**, and devices whose signal changed by the variation threshold are **Moving**.

The node replies `BASELINE_ACK:WATCHING` to `BASELINE_WATCH`, or `BASELINE_ACK:NOT_RUNNING` if no baseline scan is monitoring. If you marked a moment, the node sends a summary to the mesh when the baseline scan ends: `BASELINE_WATCH: New=<n> Gone=<n> Moved=<n> Both=<n>`.

## Resetting the baseline

To delete the learned baseline from the node's memory and from the SD card, press **Reset** on the Scan tab, or send `@AH01 BASELINE_RESET`. The node replies `BASELINE_RESET_ACK:OK`, or `BASELINE_RESET_ACK:BUSY` while a scan runs.

## Settings

| Setting | What it does | Default | Range |
|---|---|---|---|
| RSSI | Ignores devices weaker than this | −60 dBm | −40 to −80 |
| Baseline | How long it learns | 5 min | 5, 10, 15 min |
| Marked Absent | Seconds unseen before a device counts as gone | 120 | 30 to 600 |
| Seen Reappear | Seconds after going missing that a return is reported | 300 | 60 to 1800 |
| RSSI Variation | Signal change that counts as moving | 20 dB | 5 to 50 |
| Triangulate new devices | Hunts each new device with the mesh, then resumes monitoring | Off | On or off |
| Triangulate for | How long each hunt runs | 60 s | 10 to 3600 s |

## If everything shows as new

The baseline was still learning, or it was cleared. Let the learning phase finish before you press **Compare from now**. On a busy site, raise the RSSI filter to keep only devices that are reliably present.

---

A baseline sees a person only through a device they carry. CSI motion (from Wi-Fi channel state information) detects the movement of a body from changes in the Wi-Fi signals around the node.

← [Drone Remote ID](Drone-Remote-ID) | **Part 5: Area monitoring** | [CSI motion](CSI-motion) →
