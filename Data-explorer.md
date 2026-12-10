The Data tab is where you read, filter, export and clear everything the node has logged to its SD card. It is part of the Full build's web UI. A Headless node keeps the same files on the SD card but has no page to show them.

## The datasets

Open the Data tab. The menu on the left, or the menu at the top on a phone, lists the datasets.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/data.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/data-phone.png">
    <img width="880" alt="Data tab, All devices" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/data.png">
  </picture></a>
</p>

1. **Datasets**: every log on the SD card, then **Campaigns** and **Clear All Data**.
2. **Summary**: the row count, the first and last time, and the top vendors.
3. **Tools**: filter the rows, pick a time range, **Refresh**, **Export** and **Clear dataset**. The eye icon above the table turns on privacy mode.

| Dataset | What it holds |
|---|---|
| **All Devices** | Every Wi-Fi and Bluetooth device the node has logged, one row per device, with its first and last time seen |
| **Probe Devices** | Devices that sent probe requests, with the network names they asked for |
| **Probe Events** | Each probe request, one row per frame |
| **Deauth Attacks** | Deauthentication and disassociation frames the node detected |
| **Drone Detections** | Remote ID broadcasts from drones |
| **Vibration Events** | Times the node was moved |
| **Baseline Stats** | The device count and settings of the current baseline |
| **System Log** | Boot, mesh and storage messages |
| **Sentinel Incidents** | Incidents logged by [Sentinel](Sentinel) |
| **Campaigns** | Starts and exports [campaigns](Campaigns). It sits under **Collect** |

## Read a dataset

Pick a dataset. The tiles above the table give the row count, the number of unique MAC addresses, the first and last time in the rows, and the most common vendor or sender. Times are in the node's time zone, which the label at the top right names.

- **Filter rows** keeps the rows that contain your text in any column.
- The time range menu keeps the last hour, the last 24 hours, or everything.
- Click a column heading to sort. The table shows 50 rows at a time. Use **Previous** and **Next**.
- The eye icon hides MAC addresses, names and GPS on screen. See [Privacy mode](Privacy-mode).

**All Devices** and **Probe Devices** load one page of 50 rows at a time. The node sorts, searches and filters the whole list on its SD card and sends only that page. **Next**, **Previous**, a column header and the search box each load a new page. After a long scan, the node first saves the new devices to its SD card, so the first page can take a few seconds.

**Probe Events**, **Deauth Attacks**, **Drone Detections**, **Vibration Events** and **Sentinel Incidents** work the same way, newest first. Search and column sorting cover the whole log, not only the rows on screen.

**System Log** loads the newest rows first. **Next** loads older rows when you reach the end of what is loaded. The first tile then reads **Rows loaded**.

## Export and clear

- **Export** downloads the dataset as it is on the node. The file is `.jsonl`, `.json` or `.log`, depending on the dataset.
- **Clear dataset** deletes that one dataset from the node and its SD card after you confirm.
- **Clear All Data**, at the bottom of the menu, clears every dataset except **Baseline Stats**. Your settings and the baseline stay. It does not wipe the node. For that, see [Secure wipe](Secure-wipe).

Neither clear can be undone. **Export** first if you need the rows.

## Campaigns and date ranges

Under **Collect**, **Campaigns** starts a campaign on this node or several, and exports one. Choosing a campaign, or a **From** and **To** time, also filters every dataset. See [Campaigns](Campaigns).

## If something does not work

- If a dataset says **No records found**, nothing has been logged to it yet. If it says **No data available**, the node could not read it. Check the SD card under System tab → **Diagnostics**.
- If a dataset says it is reading the list from the SD card, the node is still saving or reading a big list. The rows on screen stay, and **Previous** and **Next** wait until the page arrives.
- If **Clear All Data** reports that some datasets failed to clear, check the SD card under System tab → **Settings** → **Storage**, then try again.

See the [HTTP API](https://github.com/lukeswitz/AntiHunter/blob/main/docs/api-reference.md) for the routes behind each dataset.

---

The Data tab shows each log on its own. To see events from every log in time order, such as to match a detection to camera footage, use the Events card.

← [Heartbeat and Battery Saver](Heartbeat-and-Battery-Saver) | **Part 8: Data** | [Results timeline](Results-timeline) →
