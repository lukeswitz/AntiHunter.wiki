A field exercise is a scenario you run with a team to practice one job with your nodes, such as watching a site overnight or hunting a device. Each one tells you what to set up, what the nodes will send, and what to decide at each step.

## How an exercise page is laid out

| Part | What it holds |
|---|---|
| Table at the top | **Players** (who does what), **Kit** (what you need), and **Time** |
| **Objectives** | What you should be able to do when you finish |
| **Setup** | The commands and settings to prepare the nodes |
| **Injects** | A timeline. Each row is something that happens, what the nodes send in response, and the decision it asks of the operator |
| **Debrief** | Questions to talk through afterward, and fixes for the usual problems |

## Who plays whom

- **Operator:** runs the nodes and reads the alerts.
- **Facilitator:** reads the injects aloud when you run the scenario as a discussion.
- **Red cell:** a teammate who plays the intruder. They carry a phone or Bluetooth tag they own. Use only devices you own.

## Running one

You can stage an exercise live, with a red cell and real devices, or run it as a tabletop discussion, where the facilitator reads each inject and the team talks through the decision. Attack injects are tabletop only.

Use nodes only where you have permission to monitor. See the [legal disclaimer](https://github.com/lukeswitz/AntiHunter/blob/main/README.md#legal-disclaimer).

## The exercises

The exercises start with one node and build up to a fleet. Run them in this order the first time.

| Exercise | Nodes | What you practice |
|---|---|---|
| [Vehicle tripwire](How-to-leave-a-node-in-a-vehicle) | 1 | A movement alert and a recording that starts on its own |
| [Overnight watch](How-to-watch-a-site-overnight) | 1 | A baseline of who belongs, then reports on who comes and goes |
| [Defend your Wi-Fi](How-to-protect-your-wifi) | 1 or more | Sentinel, false alarms from your own gear, and attack response |
| [Drone overwatch](How-to-watch-for-drones) | 1 or more | Drone Remote ID on the node and on the Command Center map |
| [Multi-node perimeter](How-to-run-several-nodes) | 2 or more | One channel, unique IDs, and a scan plan for each node |
| [Locate a device](How-to-locate-a-device) | 3 or more, with GPS | Triangulating a hidden device |
| [Alerts on your phone](How-to-get-alerts-on-your-phone) | Any | Sending node alerts to your phone |

---

Start with the vehicle tripwire, which needs a single node.

← [Several sites](Several-sites) | **Part 10: Field exercises** | [Vehicle tripwire](How-to-leave-a-node-in-a-vehicle) →
