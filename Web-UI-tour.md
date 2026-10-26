The web UI is the page the Full build serves on the node's own Wi-Fi access point. Join the `Antihunter` network, open `http://192.168.4.1`, and log in as `admin`. It has five tabs.

<p align="center">
  <img width="880" alt="Scan tab" src="https://github.com/lukeswitz/AntiHunter/raw/main/docs/img/scan-tab.jpg" />
</p>

## Tabs

- **Scan** — pick a scan, the radio, and a duration, then **Start Scan**. This is where every detector starts.
- **Results** — the output of the running or last scan, formatted per scan type. Packet-capture files download from here.
- **System** — diagnostics, the fleet, and all settings. See below.
- **Data** — the logs stored on SD: devices, probes, deauths, drones, vibrations, incidents, and campaigns. Export them from here.
- **Sentinel** — background attack detection, its detectors, the activity cards, and the incident log. See [Sentinel](Sentinel).

## System tab

| Section | What it holds |
|---|---|
| **Diagnostics** | Uptime, memory, SD, GPS, clock, and sensors |
| **Fleet** | Nodes and mesh radios heard on the mesh |
| Settings → **Scanning** | Signal filter, RF environment, scan profile, channels |
| Settings → **Node & mesh** | Node ID, mesh, heartbeat, repeat filter |
| Settings → **Access point** | Network name, password, web login |
| Settings → **Sensors & power** | Vibration alert and scan, Battery Saver |
| Settings → **Storage** | SD status and repair |
| Settings → **Appearance** | Theme and color palette |
| Settings → **Danger zone** | Erase key, Wipe now, auto-erase, factory reset |

## Privacy Mode

The **Privacy** button hides MAC addresses, network names, and GPS on screen, for screenshots. Saved files still contain the real values.

## Appearance

The default is **Paper dark**, a dark theme with a lime accent. A blue palette and a light theme are under Settings → **Appearance**. The browser remembers your choice.
