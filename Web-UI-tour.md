The web UI is the page the Full build serves on the node's own Wi-Fi access point. Join the `Antihunter` network (default password `antihunt3r123`), and open `http://192.168.4.1`. The web login is off by default. If you turned it on, log in as `admin`. The password is the network password until you set a separate web password. It has five tabs.

<p align="center">
  <img width="880" alt="Scan tab" src="https://github.com/lukeswitz/AntiHunter/raw/main/docs/img/scan-tab.jpg" />
</p>

## Tabs

- **Scan** — pick a scan, the radio, and a duration, then **Start Scan**. This is where every detector starts.
- **Results** — the output of the running or last scan, formatted per scan type. Packet-capture files download from here. An [Events](Results-timeline) card under the results lists every logged event by date and time.
- **System** — diagnostics, the fleet, and all settings. See below.
- **Data** — the logs stored on SD. The menu on the left lists the datasets: **All devices**, **Probe devices**, **Probe events**, **Deauth attacks**, **Drone detections**, **Vibration events**, **Baseline stats**, **System log**, and **Sentinel incidents**. Under **Collect**, **Campaigns** starts and exports [campaigns](Campaigns). Each dataset has a filter box, a time range, **Export**, and **Clear dataset**. A campaign and a From and To time also filter every dataset. **Clear all data** clears every dataset at once. See [Data explorer](Data-explorer).
- **Sentinel** — background attack detection, its detectors, the activity cards, and the incident log. See [Sentinel](Sentinel).

On a phone, the five tabs fit in one row at the top of the screen.

## System tab

| Section | What it holds |
|---|---|
| **Diagnostics** | Uptime, memory, SD, GPS, clock, and sensors. Under **Hardware**, **Set RTC from this browser's clock** sets the node's clock from the device you browse with |
| **Fleet** | Nodes and mesh radios heard on the mesh, with **Status**, **Stop** and **Schedules** for each node. See [Fleet management](Fleet-management) |
| Settings → **Scanning** | Signal filter, RF environment, scan profile, channels, Wi-Fi band (C5) |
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
