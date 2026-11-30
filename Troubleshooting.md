Each entry is a problem and what to check. They run in the order you hit them: flashing, connecting, the mesh, then scanning. Each feature page also has an "if it misbehaves" section for that feature.

## The web flasher does not see the node

Use Chrome or Edge on a desktop. Phone browsers and other desktop browsers cannot flash. Try a different USB cable, since some are charge-only. Close any serial monitor that is holding the port. See [Flash a node](Flash-a-node).

## There is no serial output

- Use a USB-C data cable, in the node's ESP32 port. The radio's own port does not show the node's log.
- Open the monitor at 115200 baud. See [USB serial](USB-serial).
- Opening the port can restart the node, so wait for the boot lines.

## I lost the erase key

Flash again with **Erase device** ticked. The node makes a new key and shows it. Settings come back from the SD card. The access point password and the web password go back to their defaults, so set them again. See [Secure wipe](Secure-wipe).

## There is no `Antihunter` Wi-Fi network

- A Headless node has no access point. Check which build you flashed. See [Full or Headless](Full-or-Headless).
- On Full, the network appears a few seconds after boot. If you changed the network name, look for the new one.

## I cannot reach the web UI

The web UI is on the Full build only. Join the `Antihunter` Wi-Fi network (password `antihunt3r123`) and open `http://192.168.4.1`. If you changed the access point name or password, use the new ones. A Headless node has no web UI. Use serial or the mesh.

If the page says `Forbidden`, open it by the node's IP address, such as `http://192.168.4.1`. The node refuses a request when the address in your browser is not its own IP address, when the request comes from another website, or when its origin does not match.

If the browser asks for a login, use the user name `admin` and your web password. Until you set one, the password is the access point password.

## The node does not answer over the mesh

Check these in order:

1. The radio's LoRa region, the Serial module in TEXTMSG mode at 115200 baud, and the RX/TX pins. See [Meshtastic radio setup](Meshtastic-radio-setup).
2. Every radio carries the same channel and key.
3. Every radio uses the same LoRa frequency slot. Renaming the primary channel moves a Meshtastic radio to a different slot, so radios with different primary channel names do not hear each other. Set the same **Frequency slot** in each radio's LoRa settings ([Meshtastic LoRa settings](https://meshtastic.org/docs/configuration/radio/lora/)).
4. Each command starts with the node ID or `@ALL`, as in `@AH01 STATUS`. The node ignores a line that does not start that way, and it ignores a misspelled command without a reply.

## A scan returns nothing

Scan the channel the traffic is on. Check that the device is not below the signal filter, and not on the [allow list](Target-scan). Some scans need the right radio set: a Wi-Fi-only scan hears no Bluetooth devices.

## Scheduled scans never run

A Headless node runs schedules only once its clock is set, from GPS or with `SETTIME` on USB serial. Confirm the clock is set and the scheduled time is in the future. A repeating schedule has a 600-second minimum interval.

## The node resets or behaves oddly on battery

Unregulated batteries cause voltage instability that can reset the node mid-scan. Use a regulated 5 V supply, as described on [Hardware and BOM](Hardware-and-BOM).

## The SD card will not mount

> [!WARNING]
> Repairing a card can erase it. Copy off anything you need first.

1. Use a FAT32 card. See [Hardware and BOM](Hardware-and-BOM).
2. Check the card under System → Settings → **Storage**.
3. Press **Repair now**. It remounts the card, and it erases the card only if every mount attempt fails.

The **Rebuild an unmountable card** switch is off by default. When it is on, the node reformats a card that will not mount at start, which erases it.

Over the mesh, `@AH01 SDR now` does the same as **Repair now**, and `@AH01 SDR on` and `@AH01 SDR off` set the switch.

## More help

Ask in [Discussions](https://github.com/lukeswitz/AntiHunter/discussions) or on [Discord](https://discord.gg/AYFzUurfmh). Report a bug in [Issues](https://github.com/lukeswitz/AntiHunter/issues).

---

If you want to change the firmware itself, the last page shows how to build it from source.

← [Alerts on your phone](How-to-get-alerts-on-your-phone) | **Part 11: Help** | [Build from source](Build-from-source) →
