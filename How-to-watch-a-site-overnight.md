This guide leaves a node watching a fixed location, logging who comes and goes and alerting on attacks, until you come back.

## What you need

- A node with an SD card and a regulated 5 V supply, or a battery pack sized for the night.
- A place to put it with a view of the area.

## 1. Learn the baseline

Start a [baseline anomaly](Baseline-anomaly) scan so the node learns which devices belong before people leave for the day. Let the learning phase finish while the site is at its normal state.

```
@ALL BASELINE_START:0:FOREVER
```

This learns for the **Baseline** setting's length, then monitors until you stop it, so it runs all night. A plain `BASELINE_START:600` monitors for only 600 seconds after learning. After learning, the node reports devices that are new, gone, or moving. New devices overnight are what you want to see.

## 2. Turn on Sentinel

Start [Sentinel](Sentinel) so the node reports Wi-Fi attacks in the background while the baseline runs.

```
@ALL SENTINEL_ON
```

Mark your own Meshtastic radios known so they do not raise alerts. See [Sentinel](Sentinel).

## 3. Record on movement

If the node can be disturbed, turn on the [vibration alert](Vibration-and-tamper) so it tells you the moment it is moved, and set a scan to run on a bump.

```
@AH01 VIBRATION_ON
@AH01 VIBSCAN_SET:1:1:300:600
```

## 4. Save power if on battery

If the node runs on battery and you only need periodic checks, Battery Saver stops scanning between heartbeats. Leave it off if you need continuous watching.

## 5. Read it in the morning

Pull the results from the [Data tab](Web-UI-tour), or send `@AH01 SUMMARY`. The baseline shows who appeared overnight; the incident log shows any attacks.

## Notes

- A baseline survives a reboot with an SD card, so a brief power blip does not lose it.
- To wipe the node if it is taken, turn on auto-erase on tamper. See [Secure wipe](Secure-wipe).
