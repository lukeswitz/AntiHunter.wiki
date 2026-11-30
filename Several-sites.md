Read this page if you run more than one Command Center, such as one at each of two sites. Each Command Center install needs its own `SITE_ID`. The Command Center uses it to tell which site an event came from. The default is `default`.

1. Set `SITE_ID` (and optionally `SITE_NAME`) before the first start, for example `SITE_ID=alpha` on one install and `SITE_ID=bravo` on the other. For Docker, use the `.env` in the repository root. For a native install, use `apps/backend/.env`.
2. Restart the backend after you change it.
3. To share data between the sites, open Config → **MQTT Federation** on each one. Give each its own **Client ID** and the same **Broker URL**. The default **Client ID** is `command-center-<siteId>`.

The [Command Center README](https://github.com/TheRealSirHaXalot/AntiHunter-Command-Control-PRO/blob/feat/meshcore/README.md) covers the broker settings under "MQTT Configuration Cheat Sheet".

---

The field exercises are scenarios you run with a team using the features from parts 4 to 9. They start with one node and end with a fleet.

← [Command Center](Command-Center) | **Part 9: Multiple nodes** | [Field exercises](Field-exercises) →
