This page is the last step before you use the node. Every unit comes with the same published defaults. Change them before you deploy, or anyone who knows the defaults can reach your node.

## Setup order for a new node

If you followed the pages before this one, steps 1 and 2 are done.


1. **Flash the firmware.** See [Flash a node](Flash-a-node).
2. **Set the LoRa region.** Without it, the radio never transmits. See [Meshtastic radio setup](Meshtastic-radio-setup).
3. **Connect.** For Full, join the `Antihunter` Wi-Fi network (password `antihunt3r123`) and open `http://192.168.4.1`. The web login is off, so no password prompt appears. For Headless, open a serial monitor at 115200 baud. See [USB serial](USB-serial).
   The first time you open the web UI, it shows the terms of use. Scroll to the end, then press **I agree**. The node saves your acceptance in the settings file on its SD card, so it does not ask again after its built-in memory is erased.
4. **Lock it down** (below).
5. **Set the clock.** On a Full node, open System tab → **Diagnostics** → **Hardware** and press **Set RTC from this browser's clock**. The node sets it from GPS once it has a fix. On Headless, type `SETTIME:<unix seconds>` on USB serial. Scheduled scans need the clock.
6. **Check that the node answers.** Send `@ALL STATUS` over the mesh. The node replies with its own ID.
7. **Run a scan**, only where you have permission.

## Lock down the defaults

- **Access point name and password:** System → Settings → **Access point**.
- **Web login:** the web UI login is off by default. When on, it asks for the user name `admin`. The password is the access point password until you set a web password under **Access point** → **Web login**, from 8 to 63 characters with no `:`. **Require login** turns the login on or off. Changing either needs the current web password. You cannot change them over the mesh. Only a Full node has a web UI.
- **Node ID:** set it in the web UI, or with `@ALL CN AH02`. Node IDs are 2 to 5 letters or digits.
- **Mesh channel:** make your own encrypted channel primary and turn off the public one. See [Meshtastic radio setup](Meshtastic-radio-setup).
- **Erase key:** the erase key is a password that every wipe command needs. Write down the key the flasher showed, and change it under System → Settings → **Danger zone**. See [Secure wipe](Secure-wipe).

## Two settings that apply to most scans

Set the signal filter and the Wi-Fi channels under [Settings](Settings).

## If you cannot reach the node

For Full, confirm you joined the `Antihunter` network and opened `http://192.168.4.1`. For the mesh, the radio needs its LoRa region set. See [Troubleshooting](Troubleshooting).

---

The node is set up. Part 3 shows the ways you control it, starting with the web UI. If you flashed Headless, it has no web UI, so skip to [USB serial](USB-serial).

← [MeshCore radio setup](MeshCore-radio-setup) | **Part 2: Installation** | [Web UI tour](Web-UI-tour) →
