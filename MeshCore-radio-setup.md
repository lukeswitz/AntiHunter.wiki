Read this page only if you want the node's radio to run MeshCore. If it runs Meshtastic, go on to [First setup](First-setup).

MeshCore is another open firmware for LoRa mesh radios. Beta firmware can use a Heltec V3 running MeshCore instead of Meshtastic. The node sends and reads only channel 0.

A node uses one radio type at a time. MeshCore and Meshtastic radios can't hear each other, so put every node in a group on the same type.

## Flash the radio

You need `git`, [PlatformIO](https://platformio.org/install/cli) and Python on your computer.

1. Plug in the Heltec's USB only, not the node's. If the node is in its case, you sometimes need a 90-degree USB-C cable to reach the Heltec's port, or you have to remove the switch.
2. Flash MeshCore with the node link turned on:

```bash
git clone https://github.com/meshcore-dev/MeshCore && cd MeshCore
PLATFORMIO_BUILD_FLAGS="-D SERIAL_RX=19 -D SERIAL_TX=20 -UENV_INCLUDE_GPS" \
  pio run -e Heltec_v3_companion_radio_usb -t upload
```

## Set the radio

```bash
pip3 install meshcore-cli
meshcore-cli -s PORT -b 115200 set radio 910.525,62.5,7,5 set_channel 0 MyTeam KEY
```

`PORT` is the radio's serial port, such as `/dev/ttyUSB0` or `COM3`. `set radio` takes the frequency in MHz, the bandwidth in kHz, the spreading factor and the coding rate. The example is the US/Canada preset. `KEY` is 32 hex characters. Make one with `openssl rand -hex 16`. A new MeshCore radio has the shared Public channel on channel 0, so replace it with your own.

## Switch the node to MeshCore

Unplug the Heltec. Plug in the node's USB, open a serial monitor at 115200 baud, and type `MESHCORE_ON` with no `@` in front. See [USB serial](USB-serial). The node replies `MESHCORE_ACK:ON` and keeps the setting after a reboot. On Full, **Settings** → **Node & mesh** → **MeshCore radio** does the same. `MESHCORE_OFF` switches back. Neither command works over the mesh.

If MeshCore is on but the node has a Meshtastic radio, the node switches back to Meshtastic and saves it as soon as the radio passes on a message from another AntiHunter node.

## Read or change radio settings later

With MeshCore on, run `meshcore-cli` on the node's own USB port. This reads the radio's settings:

```bash
meshcore-cli -s PORT:dtr=1,rts=1 -b 115200 infos
```

Put a command such as `set radio ...` in place of `infos` to change a setting. While you do this, the node passes your frames to the radio and pauses its own mesh traffic. It resumes when the port has been idle for 10 seconds.

## Long replies

A reply longer than about 150 bytes goes out in parts, because the radio limits one text. Until the radio first answers, the limit is lower, 127 bytes. A part cut in the middle of a line ends with ` +`, and the [Command Center](https://github.com/TheRealSirHaXalot/AntiHunter-Command-Control-PRO) joins it to the next part.

## If the flash tool gets no reply

Check that every Heltec header pin is soldered.

---

The node and its radio are ready. Before you deploy it, change the defaults that every unit ships with.

← [Meshtastic radio setup](Meshtastic-radio-setup) | **Part 2: Installation** | [First setup](First-setup) →
