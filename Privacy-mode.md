Privacy mode is a screen filter in the web UI that hides MAC addresses, device names, network names and GPS positions. It changes only what the page shows. Turn it on before you show the screen to someone else.

## Turn it on

Press **Privacy** on a tab that has the button. The button changes style while the mode is on. Press it again to turn the mode off.

| Tab | Where the **Privacy** button is |
|---|---|
| **Results** | In the results header, beside **Sort** and **Clear** |
| **System** | Beside **Ping Nodes**, in the **Fleet** section |
| **Data** | On the **Data** tab |
| **Sentinel** | Beside **Start Sentinel** |

Turning the mode off reloads the target list, the results and the allowlist from the node.

## What it hides

| Item | What you see instead |
|---|---|
| MAC addresses | `XX:XX:XX:XX:XX:XX` |
| Network names | A hash in place of the name |
| Device names, after a `Name:` label | `REDACTED` |
| GPS coordinates | `REDACTED` |
| Map links | The link is removed, and its label reads `REDACTED` |

Hover text is scrubbed too. Text boxes, such as the target list, are scrubbed when you turn the mode on.

## What it does not hide

Privacy mode changes only the live web UI. The files and data outside the page keep the raw values.

- The `/export` route returns the raw target list. Privacy mode does not change it.
- SD card logs and files keep the raw values, GPS coordinates included.
- Mesh alerts can contain GPS coordinates.

Review any file before you post it publicly or attach it to a report.

## Limits

- The mode is saved in each browser, not on the node. A new browser starts with the mode off.
- You cannot save the allowlist while the mode is on. The web UI asks you to turn **Privacy** off first.

---

Privacy mode only changes the screen. If a node could be lost or taken, you can erase its data, on command or automatically when it is moved.

← [SD card](SD-card) | **Part 8: Data** | [Secure wipe](Secure-wipe) →
