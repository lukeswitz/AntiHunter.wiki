Building from source means compiling the firmware yourself with PlatformIO and flashing the result. Flash from the [Web Flasher](https://lukeswitz.github.io/AntiHunter/) unless you want to change the firmware or build a branch.

## What you need

[PlatformIO Core](https://platformio.org/install/cli), Git, and a USB data cable. The C5 builds need PlatformIO Core 6.2.0 or later. If `pio` finds more than one board, set the port: `pio run -e AntiHunter-full -t upload --upload-port <port>`.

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

- `main` — the stable S3 build.
- `beta` — adds [CSI motion](CSI-motion) and the [MeshCore radio](MeshCore-radio-setup) link.
- `feat/c5` — the [ESP32-C5](DIGI-C5) builds. Run `git checkout feat/c5`, then use the `AntiHunter-c5-full` and `AntiHunter-c5-headless` environments.

## Checks before a pull request

```bash
make lint       # cppcheck, the CI version
make build      # Full and Headless
```

See [CONTRIBUTING.md](https://github.com/lukeswitz/AntiHunter/blob/main/CONTRIBUTING.md) for the pull-request steps and code style.

---

This is the last page of the wiki. [Home](Home) has the map of all eleven parts.

← [Troubleshooting](Troubleshooting) | **Part 11: Help** | [Home](Home) →
