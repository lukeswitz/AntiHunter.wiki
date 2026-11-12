> **(Beta).** CSI motion detection runs only in the Beta firmware.

The node alerts when something moves nearby, even through a wall. It reads the change in Wi-Fi signals that a moving body causes. It needs ongoing Wi-Fi traffic in the area, and it detects movement, not a person standing still.

<p align="center">
  <img width="880" alt="CSI motion detection" src="https://github.com/lukeswitz/AntiHunter/raw/main/docs/img/csi-motion.jpg" />
</p>

## How it works

A person moving through a room changes how Wi-Fi signals reach the node. The node measures that change on the Wi-Fi frames it already hears and alerts when the change is large enough for long enough. It is passive and does not transmit. Each link is scored by the lag-one autocorrelation of its CSI power, the statistic from [WiDetect](https://doi.org/10.1145/3351280) (ACM IMWUT 3(3), 2019).

## Start

- **Web UI:** Scan tab → **CSI Motion Detection** → **Start Scan**.
- **Over mesh:** `@ALL CSI_MOTION_START:0:FOREVER` runs until `@ALL STOP`.

## Sensitivity

| Sensitivity | Behavior |
|---|---|
| **Low** (default) | Fewest false alarms. Two transmitters must agree |
| **Medium** | Two transmitters, or one with a very strong change (4× the trigger) |
| **High** | Like Medium, with a lower trigger and shorter dwell. Alerts sooner, expect false alarms |

Set it with `@AH01 CSI_CFG:SENSITIVITY=LOW` (or `MEDIUM`, `HIGH`, or a number). `@AH01 CSI_RECAL` returns to the default.

## If it alerts in an empty room

Turn on **Per-packet score to serial**, note the highest `sig` value with the room empty, and set the trigger level slightly above it. If the empty-room and walking scores overlap, move the node.

> [!WARNING]
> If you turn off **Listen only, never transmit**, the node sends Wi-Fi probe requests when traffic is low. A C5 also sends null-data frames to stations on its access point and to tracked links. Anyone nearby can see them.

## On a C5 board

A C5 separates movement from background less cleanly than an S3, and its trigger scale is different. Do not copy a trigger value between the two boards. See [DIGI C5](DIGI-C5).
