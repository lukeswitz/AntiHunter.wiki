The device classifier labels each Bluetooth device by what it is, such as AirPods, a Tile tag, a DJI drone, or a tire-pressure sensor. It reads the device's own advertisement. It is passive and never connects to anything. It works on Bluetooth Low Energy advertisements only.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/results-device.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/results-device-phone.png">
    <img width="880" alt="Device classifier results" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/results-device.png">
  </picture></a>
</p>

Box 3 counts the devices of each class. Each Bluetooth row below it carries its label, such as **AIRPODS**. The other boxes are explained under [Results tab](Web-UI-tour#results-tab).

## How it works

Most Bluetooth Low Energy devices broadcast an advertisement. It can carry a manufacturer ID (which company made the device), service UUIDs (what the device offers), service data, and an appearance code (what kind of device it says it is). The classifier reads those fields and works out what the device is.

It decodes the continuity and pairing protocols of Apple (AirDrop, AirPods, Handoff, FindMy, and the Nearby state such as locked or active), Microsoft (Connected Devices and Swift Pair), Google (Fast Pair), and Samsung (Buds and SmartTag). Apple labels include `AirPlay-Target`, `AirPlay-Source`, `Tethering-Target`, `Tethering-Source`, and `Nearby-<state>`, such as `Nearby-Locked` or `Nearby-Active`. Microsoft labels carry the device type of a Connected Devices beacon, such as `CDP-WinDesktop` or `CDP-iPhone`, and the mode of a Swift Pair beacon: `SwiftPair-LE`, `SwiftPair-BREDR`, or `SwiftPair-Dual`. Fast Pair shows as `FastPair`. For other devices it matches the advertisement against a built-in table of 178 device labels, then uses the advertised appearance.

The labels fall into 15 groups: Phone, Tag, Audio, Wearable, Vehicle, Drone, Camera, Radio, Glasses, Health, Lock, Home, Computer, Input, and Beacon. A device scan shows a count for each group it heard, and each device row carries its label.

## Start

The classifier runs inside every scan that hears Bluetooth. It is on by default.

- **Web UI:** Scan tab → the **Classify BLE devices** switch. It shows for the scans that label Bluetooth devices: Target Scan, Device Discovery, Probe Request Scanner, Randomized MAC Tracer and Baseline Anomaly Sniffer. The label appears on each Bluetooth row in the results.
- **Over mesh:** `@ALL BLE_CLASSIFY:1` turns it on, `@ALL BLE_CLASSIFY:0` turns it off. The node replies `CONFIG_ACK:BLE_CLASSIFY:1`.

## Settings

| Setting | What it does | Default | How to change |
|---|---|---|---|
| Classify BLE devices | Labels Bluetooth devices by type | On | Scan tab switch, or `@ALL BC off` / `on` |

Turning it off saves processing time and memory on a busy channel. Labels already found stay. The setting is saved on the node.

## If a device shows no label

A device shows no label when its advertisement carries nothing that identifies it. This is normal for a phone that has randomized its address and strips its service data, and for a device that advertises only a bare address. The classifier does not guess.

## Reference

Names of attack tools come from [Sentinel](Sentinel), not from the classifier. [Device discovery](Device-discovery) shows how a scan presents the labels. Vendor names for Wi-Fi and Bluetooth MACs come from the built-in vendor table, shown as `V=` on each row.

---

A label tells you what a device is. The networks a phone or laptop asks for can tell you where it has been. The probe request scanner records them.

← [Device discovery](Device-discovery) | **Part 4: Device detection** | [Probe requests](Probe-requests) →
