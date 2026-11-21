Each entry is a problem and what to check, in setup order. Each feature page also has an "if it misbehaves" section for that feature.

## I cannot reach the web UI

The web UI is on the Full build only. Join the `Antihunter` Wi-Fi network (password `antihunt3r123`) and open `http://192.168.4.1`. If you changed the access point name or password, use the new ones. A Headless node has no web UI; use serial or the mesh.

If the page says `Forbidden`, open it by the node's IP address, such as `http://192.168.4.1`. The node refuses a request when the address in your browser is not its own IP address, when the request comes from another website, or when its origin does not match. If the browser asks for a login, use the user name `admin` and your web password. Until you set one, the password is the access point password.

## The node does not answer over the mesh

Check the radio settings on [Meshtastic radio setup](Meshtastic-radio-setup): the LoRa region, the Serial module in TEXTMSG mode at 115200 baud, the RX/TX pins, and the channel. Start each command with the node ID or `@ALL`, as in `@AH01 STATUS`. The node ignores a line that does not start that way, and it ignores a misspelled command without a reply. Check that every radio uses the same LoRa frequency slot. Renaming the primary channel moves a Meshtastic radio to a different slot, so radios with different primary channel names do not hear each other. Set the same **Frequency slot** in each radio's LoRa settings ([Meshtastic LoRa settings](https://meshtastic.org/docs/configuration/radio/lora/)).

## The web flasher does not see the node

Use Chrome or Edge on a desktop; phone browsers and other desktop browsers cannot flash. Try a different USB cable, since some are charge-only. Close any serial monitor holding the port.

## A scan returns nothing

Scan the channel the traffic is on. Check that the device is not below the signal filter, and not on the [allowlist](Target-scan). Some scans need the right radio set: a Wi-Fi-only scan hears no Bluetooth devices.

## Scheduled scans never run

A Headless node runs schedules only once its clock is set, from GPS or over the mesh. Confirm the clock is set and the scheduled time is in the future. A repeating schedule has a 600-second minimum interval.

## The node resets or behaves oddly on battery

Unregulated batteries cause voltage instability that can reset the node mid-scan. Use a regulated 5 V supply, as described on [Hardware and BOM](Hardware-and-BOM).

## The SD card will not mount

Use a FAT32 card (see [Hardware and BOM](Hardware-and-BOM)). Check SD status under System → Settings → **Storage**, which can also repair a card. **Repair now** remounts the card and erases it only if every mount attempt fails. The **Rebuild an unmountable card** switch is off by default. When it is on, the node reformats a card that will not mount at start, which erases it. Over the mesh, `@AH01 SD_REPAIR:NOW` does the same as **Repair now**, and `SD_REPAIR:ON` and `SD_REPAIR:OFF` set the switch.

## More help

Ask in [Discussions](https://github.com/lukeswitz/AntiHunter/discussions) or on [Discord](https://discord.gg/AYFzUurfmh). Report a bug in [Issues](https://github.com/lukeswitz/AntiHunter/issues).
