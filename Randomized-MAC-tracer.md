> **Experimental.** The tracer may link the wrong devices or miss a link. Treat its results as leads, not proof.

Phones and laptops change their Wi-Fi and Bluetooth MAC address on a schedule to avoid tracking. The randomized MAC tracer links those addresses back to one device and gives it a stable ID, such as `T-00A3`. Use that ID in a [target scan](Target-scan) or [triangulation](Triangulation) like a real MAC. It has no fixed device limit: when memory fills, the oldest devices move to the SD card.

<p align="center">
  <a href="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/randomization.png"><picture>
    <source media="(max-width: 700px)" srcset="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/randomization-phone.png">
    <img width="880" alt="Randomized MAC tracer results" src="https://raw.githubusercontent.com/wiki/lukeswitz/AntiHunter/images/randomization.png">
  </picture></a>
</p>

1. **A linked device**: its address, radio, channel, vendor, network, number of linked MACs, signal and confidence.
2. **Tracer ID**: use it in a target scan or triangulation like a MAC.
3. **Details**: sessions, probes, signal range, timing and signal consistency, the signature, and every linked MAC.
4. **Live sessions**: addresses heard but not linked yet.

## How it works

The tracer works the same way for every brand. It links a new address to a device in one of four ways. The first three are for Bluetooth and need at least three signals from each address.

| Link | A new address joins a device when |
|---|---|
| Same code | It starts with 5 or more bytes in a row that the older address ended with |
| Handover | It starts within 20 seconds after an older address stops, sends the same kind of message, and its signal strength and timing make one device likelier than two |
| Side by side | Both addresses send at once for about a minute, and their signal strength and times on air look like one device |
| Wi-Fi | Its radio settings, frame counter, signal strength and time fit that device best |

The tracer waits at least 11 seconds before it decides on a handover, because the older address may come back. When a link turns out to be wrong, the tracer takes it back, and the addresses that leave get a new ID.

The research behind each link is listed under [Research](#research) at the end of this page.

## Start

- **Web UI:** Scan tab → **Randomized MAC Tracer** → **Start Scan**.
- **Over mesh:** `@ALL RS both 5m` traces for 5 minutes. `both` is the radio and `5m` is the run time. Stop it early with `@ALL X`. One scan runs at a time.

| Setting | What it does | Default |
|---|---|---|
| Radio | `0` Wi-Fi, `1` Bluetooth, `2` both | both |
| Duration | Seconds, 0 to 86400. `0` runs until `STOP` | You set it each time |

Each linked device gets an ID of the form `T-xxxx`. `@ALL RANDOMIZATION_RESET` clears all tracked devices.

## Reading the results

A device block shows the track ID, vendor, linked addresses, confidence score, and matched signatures. The confidence depends on how the addresses were linked, and a device shows the lowest one:

| Confidence | How the addresses were linked |
|---|---|
| 1.00 | Same code, or only one address |
| 0.95 | Handover |
| 0.90 | Side by side, or Wi-Fi |

**Real MAC** shows a permanent address that the device leaked. The tracer does not use it to link addresses.

## If it links the wrong devices

Two devices with the same signal strength that change address within the same few seconds can be swapped.

A phone that sends from several addresses at once can show as two or more devices for several minutes. Let the trace run until the phone changes its address. When its addresses change together, the tracer has stronger evidence that they are one device.

## If the trace replies FAILED

The node replies `RANDOMIZATION_ACK:FAILED` after `STARTED` when the trace cannot run. The node ran out of memory, a radio the trace needs did not start, or a previous scan was still sending results over the mesh. Wait for the other scan to finish, then start the trace again. In mode `2` (Wi-Fi and Bluetooth) the trace stops when Bluetooth does not start. It does not fall back to Wi-Fi only.

## Research

| Link | What it compares | Research |
|---|---|---|
| Same code | Bytes in the advertisement that change out of step with the Bluetooth address | Becker et al., PoPETs 2019 |
| Handover | The pause, how often each address was heard, signal strength, and equal bytes | Akiyama and Taniguchi, IEICE ComEx 2024 |
| Handover, Wi-Fi | All changes near each other are matched at once, and a new device is one of the choices | Tan and Chan, INFOCOM 2021 |
| Wi-Fi | The fields in a probe request and their order, and the 802.11 sequence counter, which keeps counting across an address change | Vanhoef et al., ASIA CCS 2016 |
| All | A wrong link counts as a worse mistake than a missed one | Sadinle, JASA 2017 |

The side by side link has no published source. Its weights, like those of the handover and Wi-Fi links, were learned from labelled recordings of real devices. The leaked permanent address is described in Martin et al., PoPETs 2017.

## References

- Vanhoef, Matte, Cunche, Cardoso, Piessens. *Why MAC Address Randomization is not Enough: An Analysis of Wi-Fi Network Discovery Mechanisms.* ASIA CCS 2016. [doi:10.1145/2897845.2897883](https://doi.org/10.1145/2897845.2897883)
- Akiyama, Taniguchi. *A device identification method from BLE advertising packets with randomized MAC addresses based on regression of received signal strength.* IEICE Communications Express 2024. [doi:10.23919/comex.2023XBL0157](https://doi.org/10.23919/comex.2023XBL0157)
- Tan, Chan. *Efficient Association of Wi-Fi Probe Requests under MAC Address Randomization.* IEEE INFOCOM 2021. [doi:10.1109/INFOCOM42981.2021.9488769](https://doi.org/10.1109/INFOCOM42981.2021.9488769)
- Martin et al. *A Study of MAC Address Randomization in Mobile Devices and When it Fails.* PoPETs 2017(4). [doi:10.1515/popets-2017-0054](https://doi.org/10.1515/popets-2017-0054)
- Becker, Li, Starobinski. *Tracking Anonymized Bluetooth Devices.* PoPETs 2019(3). [doi:10.2478/popets-2019-0036](https://doi.org/10.2478/popets-2019-0036)
- Sadinle. *Bayesian Estimation of Bipartite Matchings for Record Linkage.* JASA 2017. [arXiv:1601.06630](https://arxiv.org/abs/1601.06630)

---

The last device scan listens for drones, which broadcast their own ID and position.

← [Target scan](Target-scan) | **Part 4: Device detection** | [Drone Remote ID](Drone-Remote-ID) →
