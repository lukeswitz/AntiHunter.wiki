The event timeline sits at the top of the Results tab. It puts every logged event on one time line, with the date and time of each, so you can line a detection up with camera footage or another sensor that AntiHunter does not know about. It is part of the Full build's web UI.

## How it works

The page asks the node for the logs it already keeps, and draws the time line in your browser. The node does not hold anything extra. The line is a strip of 96 blocks. A darker block has fewer events and a brighter block has more.

The timeline covers these kinds of event. Each has a button above the strip, and you can switch any of them off.

| Button | Where the events come from |
|---|---|
| **Devices** | The first and last time each device was seen, from the device list on the SD card |
| **Sentinel** | Incidents logged by [Sentinel](Sentinel) |
| **Deauth** | Deauthentication and disassociation frames |
| **Drones** | Drone Remote ID detections |
| **Movement** | Times the node was moved |
| **Probe hits** | Probe requests the node flagged as a hit |

Times are in the node's time zone, as the label above the strip says. An event the node logged before its clock was set has no date, so the timeline leaves it out. Set the clock first. See [First setup](First-setup).

## Read it

1. Open the Results tab. The timeline loads on its own and fills in as the device list arrives.
2. The two times under the strip are the start and end of the range shown. The table below it lists the newest events, each with its date and time, such as `11/20 8:05 PM`.
3. Tap a block to list the events in that block. Tap the same block again to go back to the whole range.

## Zoom and move

| Control | What it does |
|---|---|
| **+** | Zooms in on the selected block, or on the middle of the strip |
| **−** | Zooms out |
| **◀** and **▶** | Move half a window earlier or later |
| **All** | Shows the full range again |
| **Refresh** | Loads the logs again. The page does this itself when you open the tab, at most once a minute |

To find two events an hour apart, tap a block, zoom in on it, then tap the next block along.

## Limits

- Each log is read from its newest 32 KB. An old event may fall outside that window. Use the [Data tab](Data-explorer) to read the full log.
- The table shows the newest 30 events for the whole range, and up to 200 for a selected block.
- **Privacy** hides MAC addresses and names in the table. See [Web UI tour](Web-UI-tour#privacy-mode).
- Without an SD card there is no device list, so the timeline shows only the other events.
