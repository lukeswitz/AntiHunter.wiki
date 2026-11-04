AntiHunter comes in two builds. Both run the same detectors. They differ in how you control the node and how much radio footprint it has.

| | Full | Headless |
|---|---|---|
| Control | Web UI, HTTP API, serial, mesh | Serial, mesh |
| Results | Results tab and `/last_results.txt` on SD | `/last_results.txt` on SD |
| Scheduled scans | Yes | Yes, once the clock is set |
| Radio footprint | Access point beacons, unless hidden | None |

Both builds set a new random Wi-Fi station address, Wi-Fi access point address, and Bluetooth address every time they start, before the radios turn on. The node's own scans and probes therefore do not send the addresses burned into the chip.

## Which to flash

Flash **Full** when you want the web UI and the HTTP API, and you can reach the node's Wi-Fi access point. It is the easiest to set up and to read.

Flash **Headless** when you want the smallest radio footprint, so the node has no access point to find. You control it over the mesh or over USB serial. Set its clock from GPS or over the mesh before scheduled scans will run.

## Changing your mind

The build is set when you flash. To switch, reflash the node with the other build from the [Web Flasher](https://lukeswitz.github.io/AntiHunter/). Your settings are stored on the node; flashing with **Erase device** on clears them and makes a new erase key.
