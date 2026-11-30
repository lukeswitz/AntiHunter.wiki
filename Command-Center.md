The Command Center is a separate server program that shows every node on one map and automates scans ([repository](https://github.com/TheRealSirHaXalot/AntiHunter-Command-Control-PRO)). It also sends node alerts to your phone.

1. Plug a Meshtastic radio into the Command Center computer. Close every other program that holds the port.
2. Config → **Serial Connection** → **Device Path** → **Select detected port**. Leave the baud at `115200` and **Send Mode** at `protobuf`.
3. Open **Console** and send `@ALL STATUS`. Each node replies.
4. Open **Map** for the live nodes, and **Nodes** for each node's status, site, last seen, location, and temperature.

One Command Center install has one local radio. Its radio must be on the same channel as the nodes.

The Command Center reaches nodes over the mesh, so it works with Full and Headless nodes. See [Full or Headless](Full-or-Headless).

---

One Command Center covers one site. If you run a second install at another site, the next page shows how to keep their data apart and share it. Otherwise, skip to [Field exercises](Field-exercises).

← [Triangulation](Triangulation) | **Part 9: Multiple nodes** | [Several sites](Several-sites) →
