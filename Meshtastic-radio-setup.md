The node talks to the mesh through a Meshtastic radio wired to it. The radio needs a few settings, and a LoRa region. Without a region, the radio never transmits.

The mesh is optional. A node works fully on its own. With a mesh, you control nodes by text message from any Meshtastic app on the node's channel, and replies and alerts come back on that channel.

## Radio settings

Set these on the Meshtastic radio:

- **Serial** module on
- Mode **TEXTMSG**
- Baud **115200**
- The pins for your board: `19 RX / 20 TX` on a Heltec V3, or `10 RX / 9 TX` on a T114
- A **LoRa region**

Soldered Core and Assembled radios come with the serial settings done but no region.

## Set it up

Use the [Meshtastic app](https://meshtastic.org/docs/software/), or the script in the repository:

```bash
pip3 install 'meshtastic[cli]' pyserial
python3 scripts/meshtastic_config.py --serial on --region US
```

## Encrypted channel

Make your own encrypted Meshtastic channel the primary one and turn off the public channel. Keep the radio's short name different from the node ID. Renaming the primary channel moves the radio to a different LoRa frequency slot, so set the same **Frequency slot** in the LoRa settings of every radio on your channel.

## Command format

Send a text message that starts with the target: `@AH01 STATUS` for one node, or `@ALL STATUS` for every node. The node ignores any line that does not start with its own ID or `@ALL`, including a line typed on its USB serial port. Node IDs and command names are not case sensitive. A line can be at most 230 characters. Most commands also have a short alias. The [mesh command reference](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md) lists them.

## Other clients

Commands and alerts are ordinary Meshtastic text messages, so any client works, including [ATAK](https://meshtastic.org/docs/software/integrations/integrations-atak-plugin/) and [MQTT](https://meshtastic.org/docs/software/integrations/mqtt/).

## Reaching a node you cannot hear

Nodes between you and a distant node relay your messages, [3 hops by default and 7 at most](https://meshtastic.org/docs/configuration/radio/lora/). A radio set to the `ROUTER` or `REPEATER` role extends range further.

## If the node never answers over the mesh

Check that a LoRa region is set, the Serial module is on in TEXTMSG mode at 115200, and the RX/TX pins match your board. Make sure your radio is on the same channel and the same LoRa frequency slot as the node.
