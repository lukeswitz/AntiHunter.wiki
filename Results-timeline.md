The **Events** card sits under Scan Results on the Results tab. It lists every logged event with its date and time, so you can line a detection up with camera footage or another sensor that AntiHunter does not know about. It is part of the Full build's web UI.

## How it works

The page asks the node for the logs it already keeps, and draws the list in your browser. The node does not hold anything extra. A strip above the list shows where the events fall in time. A darker block has fewer events and a brighter block has more.

The card covers these kinds of event. Pick one in the type list, or leave it on **All types**.

| Type | Where the events come from |
|---|---|
| **Devices** | The first and last time each device was seen, from the device list on the SD card |
| **Sentinel** | Incidents logged by [Sentinel](Sentinel) |
| **Deauth** | Deauthentication and disassociation frames |
| **Drones** | Drone Remote ID detections |
| **Movement** | Times the node was moved |
| **Probe hits** | Probe requests the node flagged as a hit |

Times are in the node's time zone. An event the node logged before its clock was set has no date, so the card leaves it out. Set the clock first. See [First setup](First-setup).

## Read it

1. Open the Results tab. The card loads on its own and fills in as the device list arrives.
2. Pick a time range: **All time**, **Last hour**, **Last 6 hours**, **Last 24 hours** or **Last 7 days**. The two times under the strip are the start and end of the range.
3. Pick a type, or leave **All types**.
4. The list shows the newest events first, under a heading for each day, such as **Today**, **Yesterday** or **Nov 22**.
5. Tap **Show more** at the bottom for the next 50 events.

The **↻** button loads the logs again. The page does this itself when you open the tab, at most once a minute.

## Limits

- Each log is read from its newest 32 KB. An old event may fall outside that window. Use the [Data tab](Data-explorer) to read the full log.
- Device events load 200 at most per range. Pick a shorter range to see older device events.
- **Privacy** hides MAC addresses and names in the list. See [Web UI tour](Web-UI-tour#privacy-mode).
- Without an SD card there is no device list, so the card shows only the other events.

---

When one node logs several jobs, the records mix together. A campaign tags each job's records with a name, so you can pull one job back out later.

← [Data explorer](Data-explorer) | **Part 8: Data** | [Campaigns](Campaigns) →
