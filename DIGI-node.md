The DIGI node is the standard AntiHunter node. It is a Seeed XIAO ESP32-S3 on the AntiHunter PCB, with a Meshtastic LoRa radio, GPS, an SD card, a vibration sensor, and a real-time clock. It covers Wi-Fi and Bluetooth on 2.4 GHz. It is the stable build that most people flash.

## What it runs

Every detector in this wiki runs on the DIGI node: [target scan](Target-scan), [device discovery](Device-discovery), [probe requests](Probe-requests), the [randomized MAC tracer](Randomized-MAC-tracer), [drone Remote ID](Drone-Remote-ID), [triangulation](Triangulation), [baseline anomaly](Baseline-anomaly), [Sentinel](Sentinel), [deauth detection](Deauth-detection), and [packet capture](Packet-capture). [CSI motion](CSI-motion) runs on the Beta build.

## Pinout (XIAO ESP32-S3)

| Function | GPIO |
|---|---|
| Vibration sensor (SW-420) | 2 |
| Clock SDA (DS3231) | 3 |
| Clock SCL (DS3231) | 6 |
| GPS RX | 44 |
| GPS TX | 43 |
| SD CS | 1 |
| SD SCK | 7 |
| SD MISO | 8 |
| SD MOSI | 9 |
| Mesh RX | 4 |
| Mesh TX | 5 |

## Flashing

Flash the Full or Headless build from the [Web Flasher](https://lukeswitz.github.io/AntiHunter/). See [Flash a node](Flash-a-node) and [Full or Headless](Full-or-Headless).

For 2.4 and 5 GHz, use the [DIGI C5](DIGI-C5). For a radar-triggered node, see [RadarNode](RadarNode).
