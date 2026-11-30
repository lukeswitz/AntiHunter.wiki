A campaign tags everything the node logs between a start and a stop with a name, so you can pull one site's or one day's data back out later.

## How it works

When you start a campaign, every log line the node writes carries the campaign name until you stop it. One survey's results stay separate from another's on the same card.

While a campaign runs, each line the node writes to its SD log starts with `[C:<name>]`, and each record in its `.jsonl` log files carries a `campaign` field. The node writes the start and stop times to `/campaigns.csv` on the SD card. A campaign that is running when the node reboots keeps running afterwards. A mesh `STATUS` reply adds `Camp:<name>` while a campaign runs.

## Start

- **Web UI:** Data tab → **Campaigns** → enter a **Name** → **Start campaign**. Check other nodes under **Nodes** to start the campaign on them too. A REC badge shows in the header while a campaign runs.
- **Over mesh:** `@ALL CS site-a` starts a campaign named `site-a`. `@ALL CX` ends it. `@ALL CQ` reports whether one is running.

A name is 1 to 23 characters long and uses only letters, digits, `-`, and `_`. Any other name gets `CAMPAIGN_ACK:INVALID`, and the node starts no campaign. Starting a campaign while another one runs stops the first one.

## Getting the data

Export the campaign's logs from the Data tab → **Campaigns** → **Export a campaign**. Pick the campaign and, if you want, a **From** and **To** time. The campaign and the dates also filter every dataset on the Data tab. Each record from the campaign window carries the name you set, so you can filter by it.

A Headless node has no web UI. Copy its SD card to your computer and run the script from the repository:

```bash
python3 scripts/campaign_report.py <sd_dir> --list
python3 scripts/campaign_report.py <sd_dir> --campaign site-a
```

`--list` shows each campaign with its start and stop time. With `--campaign`, the script prints one line for each file that holds rows from that campaign: the number of rows, the first and last time, the number of different MAC addresses, and the most common types. To summarize a time span instead, use `--from` and `--to` with times such as `"2026-10-07 21:00:00"`, and leave out `--campaign`.

## If records are not tagged

A campaign tags only the records written while it is running. Start the campaign before the scan, and confirm it is running with `CAMPAIGN_STATUS`. Records written before the start or after the stop are not tagged.

---

Every log, capture and database in this part is a file on the SD card. The next page lists those files and what to do when the card will not mount.

← [Results timeline](Results-timeline) | **Part 8: Data** | [SD card](SD-card) →
