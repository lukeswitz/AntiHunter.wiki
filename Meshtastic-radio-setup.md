The node talks to the mesh through a Meshtastic radio wired to it. Meshtastic is open firmware for LoRa radios, and LoRa is the long-range, low-power radio it uses. The radio needs a few settings, and a LoRa region. Without a region, the radio never transmits.

The mesh is optional. A node works fully on its own. With a mesh, you control nodes by text message from any Meshtastic app on the node's channel, and replies and alerts come back on that channel.

## Radio settings

Set these on the Meshtastic radio:

- Turn the **Serial** module on.
- Set the mode to **TEXTMSG**.
- Set the baud to **115200**.
- Set the pins for your board: `19 RX / 20 TX` on a Heltec V3, or `10 RX / 9 TX` on a T114.
- Set a **LoRa region**.

Soldered Core and Assembled radios come with Meshtastic flashed and the serial settings done, but no region. On a Parts Kit or a Bare PCB, flash the latest stable Meshtastic onto the radio first, at [flasher.meshtastic.org](https://flasher.meshtastic.org). Plug in the radio's own USB port for that, not the ESP32's.

## Set it up

Use the [Meshtastic app](https://meshtastic.org/docs/software/), or the script in the repository:

```bash
pip3 install 'meshtastic[cli]' pyserial
python3 scripts/meshtastic_config.py --serial on --region US
```

To check the link, send `@ALL STATUS` from your phone. Each node answers with its own ID, as in `AH01: STATUS: Mode:WiFi+BLE Scan:IDLE Hits:0 ...`.

## Encrypted channel

Meshtastic starts on a public channel with a well-known key. Anyone in range can read what it carries. Make your own channel first.

1. In the Meshtastic app, create a new channel with a generated key and a name of your own.
2. Make it the primary channel.
3. Turn off the public default channel.
4. Share the channel to every node's radio and to your phone, by QR code or channel URL. Every radio must carry the same channel.
5. Set the same **Frequency slot** in the LoRa settings of every radio. Renaming the primary channel moves a radio to a different slot.

Keep the radio's short name different from the node ID, because the node ignores a message whose sender name equals its own ID.

## Command format

Send a text message that starts with the target: `@AH01 STATUS` for one node, or `@ALL STATUS` for every node. The node ignores any line that does not start with its own ID or `@ALL`. A line typed on its USB serial port follows the same rule, except for a few USB-only commands. See [USB serial](USB-serial). Node IDs and command names are not case sensitive. A line can be at most 230 characters. Most commands also have a short alias. The [mesh command reference](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md) lists them.

## Other clients

Commands and alerts are ordinary Meshtastic text messages, so any client works, including [ATAK](https://meshtastic.org/docs/software/integrations/integrations-atak-plugin/) and [MQTT](https://meshtastic.org/docs/software/integrations/mqtt/) (a message broker that forwards mesh traffic over the internet).

## Reaching a node you cannot hear

Nodes between you and a distant node relay your messages, [3 hops by default and 7 at most](https://meshtastic.org/docs/configuration/radio/lora/). A radio set to the `ROUTER` or `REPEATER` role extends range further.

## If the node never answers over the mesh

Check that a LoRa region is set, the Serial module is on in TEXTMSG mode at 115200, and the RX/TX pins match your board. Make sure your radio is on the same channel and the same LoRa frequency slot as the node.

---

If your radio runs MeshCore instead of Meshtastic, the next page replaces this one. If it runs Meshtastic, skip to [First setup](First-setup).

← [Flash a node](Flash-a-node) | **Part 2: Installation** | [MeshCore radio setup](MeshCore-radio-setup) →
