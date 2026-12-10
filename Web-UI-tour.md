This part covers the three ways you control a node yourself: the web UI on this page, then USB serial and mesh commands. Every scan in the later parts starts from one of them.

The web UI is the page the Full build serves on the node's own Wi-Fi access point. Join the `Antihunter` network (default password `antihunt3r123`), and open `http://192.168.4.1`. The web login is off by default. If you turned it on, log in as `admin`. The password is the network password until you set a separate web password. It has five tabs.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/scan.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/scan-phone.png">
    <img width="880" alt="Scan tab" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/scan.png">
  </picture></a>
</p>

1. **Status** shows what the node is doing, and the time left on a scan. Click **SENTINEL** to turn Sentinel on or off.
2. **Scans**: pick one of the nine scans. Its settings load below.
3. **Settings for this scan** holds the scan mode, the duration or **Forever**, and switches such as **Classify BLE devices**.
4. **Schedule**: runs this scan at set times, even with the page closed. The scheduled scans are listed under it. See [Scheduled scans](Scheduled-scans).
5. **Fleet plan**: puts scans on the schedules of other nodes, one row per node. See [Device discovery](Device-discovery#fleet-plan).

## Tabs

- **Scan**: pick a scan, the radio, and a duration, then press **Start Scan**. Every detector starts here.
- **Results** shows the output of the running or last scan, laid out for each scan type. Packet-capture files download from here. An [Events](Results-timeline) card under the results lists every logged event by date and time.
- **System** holds diagnostics, the fleet, and all settings. See below.
- **Data** shows the logs stored on the SD card. The menu on the left lists the datasets: **All Devices**, **Probe Devices**, **Probe Events**, **Deauth Attacks**, **Drone Detections**, **Vibration Events**, **Baseline Stats**, **System Log**, and **Sentinel Incidents**. Under **Collect**, **Campaigns** starts and exports [campaigns](Campaigns). Each dataset has a filter box, a time range, **Export**, and **Clear dataset**. A campaign and a From and To time also filter every dataset. **Clear All Data** clears every dataset except **Baseline Stats**. See [Data explorer](Data-explorer).
- **Sentinel** runs attack detection in the background, and holds its detectors, the activity cards, and the incident log. See [Sentinel](Sentinel).

On a phone, the five tabs fit in one row at the top of the screen.

## Results tab

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/results-device.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/results-device-phone.png">
    <img width="880" alt="Results tab during a device discovery scan" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/results-device.png">
  </picture></a>
</p>

1. **Mesh TX** shows how many results have gone out over the mesh, out of the total. Click it to cancel the rest.
2. The toolbar sorts the list and reverses the order. The trash icon empties the results, and the eye icon above the list hides addresses and names.
3. The device classes show how many devices of each kind the scan found, and the strongest signal of each.
4. Each device shows its name, MAC, radio, channel, security, estimated distance, vendor and signal strength.

## System tab

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/system.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/system-phone.png">
    <img width="880" alt="System tab, Diagnostics" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/system.png">
  </picture></a>
</p>

1. **Sections**: **Diagnostics** and **Fleet**, then the settings groups. On a phone this is a menu at the top.
2. **Diagnostics views**: **Overview**, **Hardware** and **Network**.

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

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/settings.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/settings-phone.png">
    <img width="880" alt="System tab, Settings, Scanning" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/settings.png">
  </picture></a>
</p>

1. **Signal filter**: the **RSSI filter** drops weaker signals, and triangulation still uses all of them. **RF environment** sets how signal strength maps to distance.
2. **Distance calibration**: listens 30 s for a device at a known distance, on this node or a mesh node. The result is kept after a reboot. Reset it when you move the node.

## Data tab

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/data.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/data-phone.png">
    <img width="880" alt="Data tab, All devices" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/data.png">
  </picture></a>
</p>

1. **Datasets**: every log on the SD card, then **Campaigns** and **Clear All Data**. On a phone this is a menu at the top.
2. **Summary**: the row count, the first and last time, and the top vendors.
3. **Tools**: filter the rows, pick a time range, **Refresh**, **Export** and **Clear dataset**. The eye icon above the table turns on privacy mode.

See [Data explorer](Data-explorer).

## Sentinel tab

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/sentinel.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/sentinel-phone.png">
    <img width="880" alt="Sentinel tab, Overview" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/sentinel.png">
  </picture></a>
</p>

1. **Stop Sentinel** stops it. The eye icon above **Sentinel Analysis** hides addresses on screen.
2. **Sections**: the detectors turned on (14 of 15 here), **Attack response**, **Mesh & thresholds**, **Activity** and **Incidents** with its count. On a phone this is a menu.
3. **Radio**: **Defend this AP** watches this node's channel. **Scan all channels** covers more, with gaps.
4. **This session**: the count for each detector in this session.

See [Sentinel](Sentinel).

## Privacy Mode

The eye icon above each list hides MAC addresses, network names, and GPS on screen, for screenshots. Saved files still contain the real values.

## Appearance

The default is **Paper dark**, a dark theme with a lime accent. A blue palette and a light theme are under Settings → **Appearance**. The browser remembers your choice.

---

The next page covers the node's USB port. You need it to see the node's log, to set the clock on a Headless node, and to command other nodes when no radio is at hand.

← [First setup](First-setup) | **Part 3: Controls** | [USB serial](USB-serial) →
