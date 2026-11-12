The DIGI node is the standard AntiHunter node. It is a Seeed XIAO ESP32-S3 on the AntiHunter PCB, with a Meshtastic LoRa radio, GPS, an SD card, a vibration sensor, and a real-time clock. It covers Wi-Fi and Bluetooth on 2.4 GHz and runs the stable build.

## What it runs

Every detector in this wiki runs on the DIGI node. [CSI motion](CSI-motion) needs the Beta build. The full list is under [What it detects](Home#what-it-detects).

## Pinout (XIAO ESP32-S3)

| Function | GPIO |
|---|---|
| Vibration sensor (SW-420) | 2 |
| Clock SDA (DS3231) | 3 |
| Clock SCL (DS3231) | 6 |
| GPS RX | 44 |
| GPS TX (unused) | 43 |
| SD CS | 1 |
| SD SCK | 7 |
| SD MISO | 8 |
| SD MOSI | 9 |
| Mesh RX | 4 |
| Mesh TX | 5 |

## Flashing

Flash the Full or Headless build from the [Web Flasher](https://lukeswitz.github.io/AntiHunter/). See [Flash a node](Flash-a-node) and [Full or Headless](Full-or-Headless).

For 2.4 and 5 GHz, use the [DIGI C5](DIGI-C5). For a radar-triggered node, see [RadarNode](RadarNode).
