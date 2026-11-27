The node saves Wi-Fi or Bluetooth traffic to the SD card as a pcap file that Wireshark opens.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/pcap.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/pcap-phone.png">
    <img width="880" alt="Packet capture" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/pcap.png">
  </picture></a>
</p>

1. **Settings**: the radio and the duration in seconds. **Advanced** holds the channels, the dwell time and the largest file size.
2. **Start Capture**: starts writing the file to the SD card. On a phone the button stays at the bottom of the screen.
3. **Recording**: the capture in progress. The dot shows it is still recording.
4. **Download**: saves the file to your computer or phone. The bin icon deletes it.
5. **AUTO**: a capture that attack response or a vibration scan started.

## Start

- **Web UI:** Scan tab → **Packet Capture** → **Start Capture**.
- **Over mesh:** `@ALL PCAP_START:0:300:0:CH1,6,11` captures Wi-Fi for 300 seconds on channels 1, 6, and 11. `@ALL PCAP_STOP` stops it.

| Value | Meaning |
|---|---|
| Radio | `0` Wi-Fi, `1` Bluetooth |
| Duration | Seconds. Required |
| Band | `0` 2.4 GHz, `1` 5 GHz, `2` both. 5 GHz needs the [C5 board](DIGI-C5) |
| Channels | Optional, such as `CH1,6,11` |

## What the file holds

Each Wi-Fi packet carries the standard radiotap header, which Wireshark reads. A Bluetooth capture uses its own link type.

## Getting the file

The file lands on the SD card. Download it from the Scan tab → **Packet Capture** → **Captures** in the web UI, or pull the card and open the `.pcap` in Wireshark.

> [!WARNING]
> Stop a capture before you cut power, or the end of the file may be lost.

## Storage limits

A capture stops by itself when its file reaches the **File size limit**. The node also refuses to start a capture when the SD card has less free space than **Keep free**, or less than 32 MB, whichever is larger. One scan runs at a time, so a capture cannot start while another scan runs.

Some captures start without you. [Attack response](Attack-response) starts one after Sentinel confirms an attack, and a vibration scan set to packet capture starts one when the node is moved. The node marks these files `auto` in the file list and puts `auto_` in the file name. Before it starts an automatic capture, it deletes the oldest automatic captures until they fit the budget and the card has the free space the floor asks for. It never deletes a capture you started yourself.

| Setting | What it does | Default | Range | How to change |
|---|---|---|---|---|
| File size limit | Largest size of one capture file. The web UI calls it **Max capture file** | 100 MB | 8 to 300 MB | Sentinel tab → **Attack response** → **Max capture file**, or `@ALL PCAP_LIMITS:150` |
| Auto-capture budget | Total space that automatic captures may use | 512 MB | 16 to 262144 MB | Sentinel tab → **Attack response** → **Auto-capture budget**, or `@AH01 PCAP_AUTO:512,256` |
| Keep free | Free space the node leaves on the card | 256 MB | 0 to 262144 MB | Sentinel tab → **Attack response** → **Keep free**, or the second number in `PCAP_AUTO` |

Send `PCAP_LIMITS` or `PCAP_AUTO` with no value to read the current setting. The node replies `PCAP_LIMITS_ACK:MAXFILE=<n>MB` or `PCAP_AUTO_ACK:BUDGET=<n>MB FLOOR=<n>MB`. A value outside the range gets `PCAP_LIMITS_ACK:INVALID`. A `PCAP_AUTO` value with no comma gets `PCAP_AUTO_ACK:INVALID`, and a budget or floor outside its range is moved to the nearest limit. The node saves the values.

The Results tab lists every capture on the card, with a download button and a delete button for each. The delete button is missing while a file is still recording.

## If the capture is empty or short

Capture on the channel the traffic is on; a capture pinned to channel 1 sees nothing on channel 6. A capture that ends when power is cut may lose its last writes, so stop it first. On a slow card, a very busy channel can drop frames.
