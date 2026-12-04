> **(Beta).** CSI motion detection runs only in the Beta firmware.

The node alerts when something moves nearby. A wall weakens the signal but does not hide the movement. It reads the change in Wi-Fi signals that a moving body causes, using CSI (channel state information), the detail a Wi-Fi radio records about how each frame traveled. It needs ongoing Wi-Fi traffic in the area, and it detects movement, not a person standing still.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/csi-motion.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/csi-motion-phone.png">
    <img width="880" alt="CSI motion detection" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/csi-motion.png">
  </picture></a>
</p>

1. **State**: **Movement** or **All quiet**, and the movement level. `1.00x` is the alert line.
2. **Last few seconds**: the movement level over time. The dashed line is the alert line.
3. **Whole session**: each block covers the time shown under the strip. Brighter blocks had more movement.
4. **Movement log**: each movement with its time, length and peak.

## How it works

A person moving through a room changes how Wi-Fi signals reach the node. The node measures that change on the Wi-Fi frames it already hears and alerts when the change is large enough for long enough. By default it is passive and does not transmit. Each link is scored with the method from [WiDetect](https://doi.org/10.1145/3351280) (ACM IMWUT 3(3), 2019).

While it runs, the node sends `CSI_MOTION: CH=<n> N=<transmitters> S=<score>` when movement starts, and `CSI_CLEAR: CH=<n> D=<s>s` when it ends, with the seconds of movement. The Results tab shows the same. One scan runs at a time. Stop it with `@ALL STOP`.

## Start

- **Web UI:** Scan tab → **CSI Motion Detection** → **Start Scan**.
- **Over mesh:** `@ALL CIM forever` runs until `@ALL X`.

## Sensitivity

| Sensitivity | Behavior |
|---|---|
| **Low** (default) | Fewest false alarms. Two transmitters must agree |
| **Medium** | Two transmitters, or one with a very strong change (4× the trigger) |
| **High** | Like Medium, with a lower trigger and shorter dwell. Alerts sooner, expect false alarms |

A transmitter is a device or access point whose Wi-Fi frames the node measures. The trigger is the score a link must pass. The dwell is how many seconds the change must last.

Set it with `@AH01 CIC sensitivity low` (or `medium`, `high`, or a number). `@AH01 CIR` clears the trigger level you set and goes back to the built-in one. In the web UI, the sensitivity menu is on the Scan tab → **CSI Motion Detection**. **Advanced** under it holds the trigger level, the dwell, the number of devices that must agree, **Listen only, never transmit** and **Per-packet score to serial**.

## If it alerts in an empty room

Turn on **Per-packet score to serial**, note the highest `sig` value with the room empty, and set the trigger level slightly above it. If the empty-room and walking scores overlap, move the node.

> [!WARNING]
> **Listen only, never transmit** is on by default. If you turn it off, the node sends Wi-Fi probe requests when traffic is low. When you start the scan with `solicit`, a C5 also sends null-data frames to the stations on its access point, or to tracked links when no station is joined. It sends each target its next frame only after the last one finishes. Anyone nearby can see them.

## On a C5 board

A C5 separates movement from background less cleanly than an S3, and its trigger scale is different. Do not copy a trigger value between the two boards. See [DIGI C5](DIGI-C5).

---

The last thing to watch is the node itself. Its vibration sensor tells you when someone moves it, and can start a scan when that happens.

← [Baseline anomaly](Baseline-anomaly) | **Part 5: Area monitoring** | [Vibration and tamper](Vibration-and-tamper) →
