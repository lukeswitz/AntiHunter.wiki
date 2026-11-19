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

## Fleet plan

**Fleet plan** sets what each node scans and when, one row per node. Each row goes onto that node's schedule. Set it up on the Scan tab under **Schedule** → **Fleet plan**. See [How to run several nodes](How-to-run-several-nodes#6-plan-what-each-node-scans).

## On a busy site

The list has no fixed size. If PSRAM runs low, the node moves the devices it heard longest ago into the device database and keeps scanning. The device database keeps every device on the SD card in `/devicedb.bin`. To keep only closer devices, raise the signal filter with `@ALL CONFIG_RSSI:-70`.

## Where devices are kept

While a scan runs, the node keeps the devices it hears in memory. When the scan ends, it saves every device to the SD card and frees that memory. A device the node has seen before picks up where it left off, so its counts keep growing from scan to scan.

The SD card holds the full record, and an 8 GB card has room for about 40 million devices. The probe list and the baseline save their devices the same way. On very large sites the device total is close but not exact.

Without an SD card, or with a full one, the node can't save devices. It counts what it couldn't save and shows a warning.
