The node can erase its settings and SD files on command, or on its own if someone moves it while auto-erase is on. A wipe needs an SD card and cannot be undone.

## The erase key

Every wipe needs the **erase key**, a password that authorizes the wipe. The node makes one on first start. After you flash, the web flasher shows it when you press **Show my erase key**. The command-line flash script (`flashAntihunter.sh`, see [Flash a node](Flash-a-node)) and `pio run -t upload` (PlatformIO, see [Build from source](Build-from-source)) print it. **Write it down.** If you flash with **Erase device** on, the node makes a new key. You can change the key under System → Settings → **Danger zone**.

Until you change the key, the node prints it in a banner on its USB serial port at every start, and a Full node shows it under **Danger zone** → **Your erase key**. After you change the key, the node no longer shows it. If you lose the key, reflash the node with **Erase device** on to get a new one. To change the key in the web UI, enter the current key under **Current key** and the new key under **New erase key**. To change it over the mesh, use `CONFIG_ERASE_PSK` (see below).

## Wipe from the web UI

Open System tab → **Settings** → **Danger zone**. Enter the key under **Erase key** and press **Wipe now**.

## Wipe over the mesh

A wipe command never sends your key. The node gives you a one-time token, and you answer it. Only `CONFIG_ERASE_PSK`, which changes the key, sends it in clear text. See below.

1. Send `@AH01 ER`. The node replies with a token.
2. Paste the token and your key into **Erase Answer** on the [Web Flasher page](https://lukeswitz.github.io/AntiHunter/). It computes the answer.
3. Send `@AH01 EF <answer>` within 5 minutes.

Five wrong answers lock erase commands for 10 minutes. A node answers one `ERASE_REQUEST` every 20 seconds, and each token works for one attempt only.

## Erase commands over the mesh

Every command below takes an answer, which you compute from a fresh token as shown above, except `AUTOERASE_STATUS` and `CONFIG_ERASE_PSK`. `CONFIG_ERASE_PSK` carries the key itself in clear text, so send it only on your own encrypted channel.

| Command | What it does |
|---|---|
| `@AH01 EF <answer>` | Wipes the node now |
| `@AH01 FR <tier> <answer>` | Resets the node and reboots it. The tier is `full`, `config`, or `data` (see below) |
| `@AH01 EC <answer>` | Stops an auto-erase countdown |
| `@AH01 AE1 <answer>` | Turns auto-erase on with the stored settings |
| `@AH01 AE0 <answer>` | Turns auto-erase off |
| `@AH01 AEQ` | Reports whether auto-erase is on and its settings. Needs no answer |
| `@AH01 CEP <new key> <current key>` | Changes the erase key |

A key you choose is 8 to 64 characters long and has no `:` or spaces in it.

## Factory reset

A factory reset reboots the node when it finishes. Pick the tier with **Factory reset** → **What to reset** under System → Settings → **Danger zone**, or with the mesh command.

| Tier | Mesh word | What it does |
|---|---|---|
| Full reset | `full` | Erases the node's saved settings and the files on the SD card |
| Settings only | `config` | Erases the saved settings, including the erase key, and removes the settings file on the SD card. Keeps the captured data |
| Data only | `data` | Erases the files on the SD card. Keeps the saved settings |

After a settings reset, the node makes a new erase key at its next start, so read it from the boot banner or the **Danger zone** page.

## Auto-erase on tamper

Auto-erase wipes the node if it is moved while armed. It is off by default. Turn it on under System → Settings → **Danger zone** → **Auto-erase on tampering**, or with `AE1`. See [Vibration and tamper](Vibration-and-tamper).

After you turn it on, the node waits for the setup period before it arms. When it then counts enough vibrations inside the detection window, it sends `TAMPER_DETECTED` and starts the erase countdown. Press **Abort tamper countdown** or send `EC` and an answer before the countdown ends to stop the wipe.

| Setting | Default | Range over the mesh |
|---|---|---|
| Setup period | 120 s | 30 to 600 s |
| Erase countdown | 30 s | 10 to 300 s |
| Vibrations required | 3 | 2 to 5 |
| Detection window | 20 s | 10 to 60 s |
| Trigger cooldown | 5 min | 5 to 60 min |

To set all five over the mesh, name each one before the answer: `@AH01 AE1 setup 2m erase 30s moves 3 window 20s cooldown 5m <answer>`. Give all five, or none to keep the stored values.

## If an erase command is refused

Over the mesh, the token expires after 5 minutes. Request a new one if it expired, and wait out the 10-minute lock after five wrong answers.

## Reference

The [mesh command reference](https://github.com/lukeswitz/AntiHunter/blob/main/docs/mesh-commands.md) lists every erase command.

---

Everything so far works on a single node. Part 9 puts several nodes on one channel and commands them from one place.

← [Privacy mode](Privacy-mode) | **Part 8: Data** | [Fleet management](Fleet-management) →
