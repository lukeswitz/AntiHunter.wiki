Phones and laptops send probe requests that name the Wi-Fi networks they are looking for. This scanner records the names each device asks for, which can show where a device has been before.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/probe-requests.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/probe-requests-phone.png">
    <img width="880" alt="Probe request scanner results" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/probe-requests.png">
  </picture></a>
</p>

1. **Saved Devices**: every device in the probe list on the SD card. **Clear** empties it.
2. **A network name**: the devices that asked for it, grouped under it.
3. **AP present**: a nearby access point answered that name. **Away** means none did.
4. **Also probing**: the other names the same device asked for. A dashed tag is a name no network answered.

## How it works

A probe request is a short message a device broadcasts to find a Wi-Fi network it already knows. The message carries the network's name. The node records each name against the device that asked for it. A `~` before a name means the node heard no network answer that probe.

## Start

- **Web UI:** Scan tab → **Probe Request Scanner** → **Start Scan**.
- **Over mesh:** `@ALL PS both 5m`. `both` is the radio and `5m` is the run time. By default the node sends only watchlist devices to the mesh. Add `all` to send every probe it hears. [Device discovery](Device-discovery) can also collect probes, with `probes`.

Stop a scan early with `@ALL X`. One scan runs at a time.

## Settings

| Setting | What it does | Default |
|---|---|---|
| Radio | `wifi`, `ble`, or `both` | both |
| Duration | A time such as `5m`, up to 1 day. `forever` runs until `X` | 60s |
| `all` | Sends every probe to the mesh, not only watchlist devices | off |

## Reading the results

The Results tab shows each device with the networks it probed for. The Data tab keeps them under **Probe devices** and **Probe events**. See [Data explorer](Data-explorer). A probe from a watchlist device goes over the mesh as `AH01: PROBE_HIT <mac> <vendor> RSSI=<n> CH=<n>`, with `SSID="<name>"` added when the probe names a network. A randomized address shows `Randomized` in place of the vendor.

A device that probes for a home or office network name suggests a place it has connected to before. A device that only sends wildcard probes, with no name, gives nothing away.

## If no names appear

Many phones probe less often, and some leave the network name out. Wake the target device, or run the scan longer.

---

Once you know which devices matter to you, put them on a watchlist. The target scan then alerts you whenever the node hears one.

← [Device classifier](Device-classifier) | **Part 4: Device detection** | [Target scan](Target-scan) →
