The node lists the Wi-Fi access points and Bluetooth devices around it, with each one's MAC address, network name, signal strength, and channel. It holds up to 200 of each. Each Bluetooth device is labeled by the [classifier](Device-classifier).

<p align="center">
  <img width="880" alt="Device discovery results" src="https://github.com/lukeswitz/AntiHunter/raw/main/docs/img/mesh-screenshot.jpg" />
</p>

## How it works

The node sweeps the channels you set and records every Wi-Fi access point and Bluetooth device it hears. The results show a count for each device class and a row per device. You can also collect the [probe requests](Probe-requests) devices send while the scan runs.

## Start

- **Web UI:** Scan tab → **Device Discovery** → **Start Scan**. Tick **Capture Probes** to collect probe requests too.
- **Over mesh:** `@ALL DEVICE_SCAN_START:2:300:+PROBE`. The `+PROBE` part is optional.

## Settings

| Setting | What it does | Default |
|---|---|---|
| Radio | `0` Wi-Fi, `1` Bluetooth, `2` both | both |
| Duration | Seconds, or `FOREVER` | — |
| Capture Probes | Also collect probe requests | off |

## Split across nodes

Several nodes can share one scan with **Split across nodes**, by radio or by channel, so a group covers more ground at once. Set it up on the Scan tab under Device Discovery.

## If the list fills up

The node holds 200 access points and 200 Bluetooth devices. On a busy site, shorten the scan or raise the signal filter with `@ALL CONFIG_RSSI:-70` so only closer devices are kept.
