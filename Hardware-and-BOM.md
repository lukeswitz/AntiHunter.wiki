A node is an ESP32 board on the AntiHunter PCB with a Meshtastic radio and a few peripherals. Buy one ready to run, or build it from the parts here. See [Choose your hardware](Choose-your-hardware) for the tiers.

## Core components

- **Seeed XIAO ESP32-S3** (8 MB flash or more), or **XIAO ESP32-C5** for 2.4 and 5 GHz
- **Meshtastic board:** Heltec V3.2 (recommended) or T114
- **GPS module**
- **SD card** (FAT32)
- **Vibration sensor** (SW-420)
- **Real-time clock** (DS3231)

> [!IMPORTANT]
> Use a regulated 5 V supply. Unregulated batteries cause voltage instability.

## Power

Inside the printed enclosure, two 18650 cells feed the UPS board, and the UPS board gives the PCB its regulated 5 V. Outside the enclosure, use a USB-C adapter, a bench supply set to 5.0 V, or a DC-DC regulator. The node draws about 160 mA idle and 600 mA while scanning. Never connect cells, a battery pack or a vehicle supply directly to the PCB.

## Pinout

The [DIGI node](DIGI-node) page has the XIAO ESP32-S3 pinout. The C5 pinout uses the same pads with different GPIO numbers. It is in [ESP32-C5.md](https://github.com/lukeswitz/AntiHunter/blob/main/docs/ESP32-C5.md).

## Full parts list and enclosure

- [Bill of materials](https://github.com/lukeswitz/AntiHunter/blob/main/hw/Prototype_STL_Files/BOM-Links.md) — every part with a buy link
- [Enclosure STL files](https://github.com/lukeswitz/AntiHunter/tree/main/hw/Prototype_STL_Files) — the printable case
- [Assembly manual (PDF)](https://github.com/lukeswitz/AntiHunter/blob/main/hw/Prototype_STL_Files/Antihunter-DIGINODE-AssemblyManual.pdf) — the full build

## Antennas

A node has three antennas: Wi-Fi/Bluetooth, LoRa, and GPS. Attach all three before you power on. Running the LoRa transceiver without a matched antenna can damage it.
