Run device discovery first at any new site. It lists what the node can hear from where it sits.

The node lists the Wi-Fi access points and Bluetooth devices around it. Each device shows its MAC address, name, signal strength, an estimated distance worked out from the signal strength, and its vendor. Wi-Fi devices also show their channel and encryption. Each Bluetooth device gets a label from the [classifier](Device-classifier) when its advertisement identifies it.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/results-device.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/results-device-phone.png">
    <img width="880" alt="Device discovery results" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/results-device.png">
  </picture></a>
</p>

1. **Mesh TX** shows how many results have gone out over the mesh, out of the total. Click it to cancel the rest.
2. The toolbar sorts the list and reverses the order. The trash icon empties the results, and the eye icon above the list hides addresses and names.
3. The device classes show how many devices of each kind the scan found, and the strongest signal of each.
4. Each device shows its name, MAC, radio, channel, security, estimated distance, vendor and signal strength.

## How it works

The node sweeps the channels you set and records every Wi-Fi access point and Bluetooth device it hears. The results show a count for each device class and a row per device. You can also collect the [probe requests](Probe-requests) devices send while the scan runs.

## Start

- **Web UI:** Scan tab → **Device Discovery** → **Start Scan**. Tick **Capture Probes** to collect probe requests too.
- **Over mesh:** `@ALL DS both 5m probes`. `both` is the radio, `5m` is the run time, and `probes` is optional.

The scan runs until its time ends. To stop it sooner, send `@ALL X`. One scan runs at a time, so a second start gets `DEVICE_SCAN_ACK:BUSY`.

## Results

The Results tab shows the scan as it runs. Every device also goes into the device list on the SD card, which the Data tab shows under **All Devices**. Over the mesh, the node sends its devices in numbered messages. When the scan ends, it sends a summary in this form: `SCAN_DONE: W=<Wi-Fi networks> B=<Bluetooth devices> U=<unique> H=<target hits> TX=<messages sent> DUP=<skipped>`. The format is in the [mesh command reference](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md). When another node started the scan, the devices also show on that node. See [Fleet management](Fleet-management#device-results-from-other-nodes), [Data explorer](Data-explorer) and [Results timeline](Results-timeline).

## Settings

| Setting | What it does | Default |
|---|---|---|
| Radio | `wifi`, `ble`, or `both` | both |
| Duration | A time such as `5m`, or `forever` | 60s |
| Capture Probes | Also collect probe requests. Over the mesh, add `probes` | off |
| BLE long range | Also hears Bluetooth 5 long range devices. Ordinary Bluetooth gets less listening time. Scan tab switch, or `@ALL BL5 on` | off |

## Fleet plan

**Fleet plan** sets what each node scans and when, one row per node. Each row goes onto that node's schedule. Set it up on the Scan tab under **Schedule** → **Fleet plan**. See [How to run several nodes](How-to-run-several-nodes#6-plan-what-each-node-scans).

## Where devices are kept

While a scan runs, the node keeps the devices it hears in memory. If its extra memory chip (PSRAM) runs low on a busy site, it moves the devices it heard longest ago to the SD card and keeps scanning. When the scan ends, it saves the rest and frees the memory. The device database keeps every device in `/devicedb.bin`. A device the node has seen before picks up where it left off, so its counts keep growing from scan to scan.

The probe list and the baseline save their devices the same way. On very large sites the device total is close but not exact. To keep only closer devices, raise the signal filter with `@ALL CR -70`. The filter is the weakest signal the node accepts, so `-70` drops anything weaker than that. See [Settings](Settings).

Without an SD card, or with a full one, the node can't save devices. It counts what it couldn't save and shows a warning.

---

The labels on Bluetooth rows, such as **AIRPODS**, come from the device classifier. The next page explains how it reads them and why some devices have none.

← [Settings](Settings) | **Part 4: Device detection** | [Device classifier](Device-classifier) →
