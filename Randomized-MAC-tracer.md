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

The tracer builds a signature for each device from the parts of its traffic that do not change with the address. A session is one stretch of traffic under one address. The tracer gives a new session a score for how well it matches a known device, and links the new address when the score passes a set level.

A link needs device evidence: a matching fingerprint, sequence numbers that continue, a shared address prefix, or a leaked global address. A global address is the device's real, permanent MAC address. Signal strength and timing add to the score but never link two addresses on their own. The tracer never links two different global addresses, because each one belongs to a different radio. The fingerprint score counts only the fields a device actually sends, so a device that sends few fields can still match its own earlier address.

The signals it scores, and the research each one comes from, are listed under [Research](#research) at the end of this page.

## Start

- **Web UI:** Scan tab → **Randomized MAC Tracer** → **Start Scan**.
- **Over mesh:** `@ALL RS both 5m` traces for 5 minutes. `both` is the radio and `5m` is the run time. Stop it early with `@ALL X`. One scan runs at a time.

| Setting | What it does | Default |
|---|---|---|
| Radio | `0` Wi-Fi, `1` Bluetooth, `2` both | both |
| Duration | Seconds, 0 to 86400. `0` runs until `STOP` | You set it each time |

Each linked device gets an ID of the form `T-xxxx`. `@ALL RANDOMIZATION_RESET` clears all tracked devices.

## Reading the results

A device block shows the track ID, vendor, linked addresses, confidence score, and matched signatures. Higher confidence means more signals agreed. A device seen only briefly links with lower confidence than one seen rotating its address several times.

## If it links the wrong devices

Reduce the number of devices in range, or shorten the trace. Two idle devices from the same vendor in the same spot look alike to the tracer. A device that never leaks its real address and rotates on a long schedule is the hardest to link.

## If the trace replies FAILED

The node replies `RANDOMIZATION_ACK:FAILED` after `STARTED` when the trace cannot run. The node ran out of memory, a radio the trace needs did not start, or a previous scan was still sending results over the mesh. Wait for the other scan to finish, then start the trace again. In mode `2` (Wi-Fi and Bluetooth) the trace stops when Bluetooth does not start. It does not fall back to Wi-Fi only.

## Research

| Signal | What it compares | Research |
|---|---|---|
| Information-element fingerprint | The capability fields in a probe request: HT and VHT capabilities, supported rates, extended capabilities, and vendor elements | Vanhoef et al., ASIA CCS 2016 |
| Information-element order | The order those fields appear in | Vanhoef et al., ASIA CCS 2016 |
| Sequence numbers | The 802.11 sequence counter, which keeps counting across an address change | Vanhoef et al., ASIA CCS 2016 |
| Inter-frame timing | The gaps between probe bursts as the device scans | Matte et al., WiSec 2016 |
| Leaked global address | Frames that still carry the device's real, permanent address | Martin et al., PoPETs 2017 |
| Rotation timing | How often the device changes its address | Fenske et al., PoPETs 2021 |
| Bluetooth payload | Identifiers in the advertisement that change out of step with the Bluetooth address | Becker et al., PoPETs 2019 |

Signal strength distribution adds weight as a heuristic without a single source. Address-prefix similarity counts as device evidence.

## References

- Vanhoef, Matte, Cunche, Cardoso, Piessens. *Why MAC Address Randomization is not Enough: An Analysis of Wi-Fi Network Discovery Mechanisms.* ASIA CCS 2016. [doi:10.1145/2897845.2897883](https://doi.org/10.1145/2897845.2897883)
- Matte, Cunche, Rousseau, Vanhoef. *Defeating MAC Address Randomization Through Timing Attacks.* WiSec 2016. [doi:10.1145/2939918.2939930](https://doi.org/10.1145/2939918.2939930)
- Martin et al. *A Study of MAC Address Randomization in Mobile Devices and When it Fails.* PoPETs 2017(4). [doi:10.1515/popets-2017-0054](https://doi.org/10.1515/popets-2017-0054)
- Becker, Li, Starobinski. *Tracking Anonymized Bluetooth Devices.* PoPETs 2019(3). [doi:10.2478/popets-2019-0036](https://doi.org/10.2478/popets-2019-0036)
- Fenske, Brown, Martin, Mayberry, Ryan, Rye. *Three Years Later: A Study of MAC Address Randomization In Mobile Devices And When It Succeeds.* PoPETs 2021(3). [doi:10.2478/popets-2021-0042](https://doi.org/10.2478/popets-2021-0042)

---

The last device scan listens for drones, which broadcast their own ID and position.

← [Target scan](Target-scan) | **Part 4: Device detection** | [Drone Remote ID](Drone-Remote-ID) →
