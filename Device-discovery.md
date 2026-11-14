The node lists the Wi-Fi access points and Bluetooth devices around it. Each device shows its MAC address, name, signal strength, an estimated distance worked out from the signal strength, and its vendor. Wi-Fi devices also show their channel and encryption. Each Bluetooth device gets a label from the [classifier](Device-classifier).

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
| BLE long range | Also hears Bluetooth 5 long range devices. Ordinary Bluetooth gets less listening time. Scan tab switch, or `@ALL BLE_LONGRANGE:1` | off |

## Split across nodes

Several nodes can share one scan with **Split across nodes**, by radio or by channel, so a group covers more ground at once. Set it up on the Scan tab under Device Discovery.

## On a busy site

The list has no fixed size. If PSRAM runs low, the node moves the devices it heard longest ago into the device database and keeps scanning. When the device database runs low too, its oldest devices move to `/devicedb_archive.jsonl` on the SD card instead of being dropped. To keep only closer devices, raise the signal filter with `@ALL CONFIG_RSSI:-70`.
