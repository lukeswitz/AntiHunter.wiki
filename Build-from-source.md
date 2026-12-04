Building from source means compiling the firmware yourself with PlatformIO and flashing the result. Flash from the [Web Flasher](https://lukeswitz.github.io/AntiHunter/) unless you want to change the firmware or build a branch.

## What you need

[PlatformIO Core](https://platformio.org/install/cli), Git, and a USB data cable. The C5 builds need the pioarduino release of PlatformIO Core, 6.2.0 or later. CI installs it with `pip install "https://github.com/pioarduino/platformio-core/archive/refs/tags/v6.2.0.zip"`. If `pio` finds more than one board, set the port: `pio run -e AntiHunter-full -t upload --upload-port <port>`.

## Build and flash

```bash
git clone https://github.com/lukeswitz/AntiHunter.git
cd AntiHunter
pio run -e AntiHunter-full -t upload        # Full: web UI on its own access point
pio run -e AntiHunter-headless -t upload    # Headless: serial and mesh only
pio device monitor -e AntiHunter-full       # serial output
```

The first build downloads the tools and takes a few minutes.

## Branches

- `main` is the stable build. It builds the S3 with `AntiHunter-full` and `AntiHunter-headless`, and the [ESP32-C5](DIGI-C5) with `AntiHunter-c5-full` and `AntiHunter-c5-headless`.
- `beta` has the same four environments, plus [CSI motion](CSI-motion) and the [MeshCore radio](MeshCore-radio-setup) link.

## Checks before a pull request

```bash
make lint       # cppcheck, the CI version
make build      # Full and Headless
```

See [CONTRIBUTING.md](https://github.com/lukeswitz/AntiHunter/blob/main/CONTRIBUTING.md) for the pull-request steps and code style.

---

This is the last page of the wiki. [Home](Home) has the map of all eleven parts.

← [Troubleshooting](Troubleshooting) | **Part 11: Help** | [Home](Home) →
