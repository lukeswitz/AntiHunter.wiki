Flashing puts the AntiHunter build you chose onto the node. You do it from your browser, with nothing to install. You can also use a script, or build it from source.

## From the browser

1. Open the [Web Flasher](https://lukeswitz.github.io/AntiHunter/) in Chrome or Edge on a desktop. Other browsers cannot flash.
2. Attach all three antennas before you power on the node.
3. Plug the node into USB.
4. Pick a channel, **Stable** or **Beta**, and a board, **ESP32-S3** or **XIAO ESP32-C5 (single-core)**. **Version** stays on **Latest**. Pick **Previous** to flash the release before it.
5. Pick **Full** (with the web UI) or **Headless** (mesh and serial only). See [Full or Headless](Full-or-Headless).
6. Tick **Erase device** for a clean flash. A clean flash makes a new [erase key](Secure-wipe), the password every wipe command needs.
7. Select **Connect & Flash** and choose the serial port.
8. When flashing finishes, keep the node plugged in. Under **2. Write Down Your Erase Key**, press **Show my erase key**, pick the same port, and write down the key.

## From the command line

```bash
curl -fsSL -o flashAntihunter.sh https://raw.githubusercontent.com/lukeswitz/AntiHunter/main/Dist/flashAntihunter.sh
chmod +x flashAntihunter.sh
./flashAntihunter.sh        # -e erases first, -c sets device parameters, -n sets them without flashing, -l lists firmware
```

The script first shows the [legal disclaimer](https://github.com/lukeswitz/AntiHunter/blob/main/docs/legal-disclaimer.md) and flashes only after you type `yes`.

To build and flash from source, see [Build from source](Build-from-source).

The flash script and `pio run -t upload` also wait up to 90 seconds after flashing for the node to report its erase key, and print it. A normal reflash, without **Erase device**, keeps the key the node already has. If it is a key you set yourself, the script prints that the node keeps it and does not show it.

## After flashing

Set the LoRa region, or the radio never transmits. See [Meshtastic radio setup](Meshtastic-radio-setup). Then [lock down the defaults](First-setup) before you deploy.

## If the flasher does not see the node

Use Chrome or Edge on a desktop. Phone browsers and other desktop browsers cannot flash. Try a different USB cable, since some are charge-only. Close any serial monitor that is holding the port.

---

The node now runs AntiHunter, but its LoRa radio has no region and cannot transmit yet. Set the radio up next.

← [Full or Headless](Full-or-Headless) | **Part 2: Installation** | [Meshtastic radio setup](Meshtastic-radio-setup) →
