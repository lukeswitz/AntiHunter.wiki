Phones and laptops send probe requests that name the Wi-Fi networks they are looking for. This scanner records the names each device asks for, which can show where a device has been before.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/probe-requests.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/probe-requests-phone.png">
    <img width="880" alt="Probe request scanner results" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/probe-requests.png">
  </picture></a>
</p>

1. **Counts**: devices and probe requests in this scan, network names asked for, and devices saved on the SD card.
2. **Saved Devices**: every device in the probe list on the SD card. **Clear** empties it.
3. **A network name**: the devices that asked for it, grouped under it.
4. **AP present**: a nearby access point answered that name. **Away** means none did.
5. **Also probing**: the other names the same device asked for. A dashed tag is a name no network answered.

## How it works

A probe request is a short message a device broadcasts to find a Wi-Fi network it already knows. The message carries the network's name. The node records each name against the device that asked for it. A `~` before a name means the node heard no network answer that probe.

## Start

- **Web UI:** Scan tab → **Probe Request Scanner** → **Start Scan**.
- **Over mesh:** `@ALL PROBE_START:2:300`. The `2` is the radio (both) and `300` is the duration in seconds. By default the node sends only watchlist devices to the mesh. Add `:+ALL` to send every probe it hears. [Device discovery](Device-discovery) can also collect probes, with `+PROBE`.

Stop a scan early with `@ALL STOP`. One scan runs at a time.

## Settings

| Setting | What it does | Default |
|---|---|---|
| Radio | `0` Wi-Fi, `1` Bluetooth, `2` both | both |
| Duration | Seconds, 0 to 86400. `0` runs until `STOP` | You set it each time |
| `+ALL` | Sends every probe to the mesh, not only watchlist devices | off |

## Reading the results

The Results tab shows each device with the networks it probed for. The Data tab keeps them under **Probe devices** and **Probe events**. See [Data explorer](Data-explorer). A probe from a watchlist device goes over the mesh as `PROBE_HIT <mac> RSSI=<n> CH=<n> SSID="<name>"`.

A device that probes for a home or office network name suggests a place it has connected to before. A device that only sends wildcard probes, with no name, gives nothing away.

## If no names appear

Many phones probe less often, and some leave the network name out. Wake the target device, or run the scan longer.
