# Sponsorship Sales Hub

A personal sales hub for the Leadership Dialogues @ Bath 2027 sponsorship campaign.
It started as a Claude artifact and is kept here as a project.

## What it does

- **Today**: a daily to-do list of people to message and follow up, with a daily goal ring, a weekly target and monthly targets worked back from the deadlines (sponsors 8 Feb 2027, exhibitors 31 Mar 2027).
- **Weekly tasks**: the plan week by week from 14 December to the event, with tick-off tasks, a progress bar per week and the weekly rhythm.
- **Radar**: prospect companies scored for fit (from `radar.json`), which you can move into your leads.
- **Leads**: every conversation, by stage, with which message people replied to.
- **Pitches**: saved messages and company versions, with send and reply counts.
- **Companies** and **People**: records with contacts, deals, notes and full history, plus an "All companies" list of everything found so far.
- **Shape an offer** and **Weekly report**: helpers for proposals and the Friday update.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: layout, styles and code in one page |
| `radar.json` | The list of prospect companies shown on the Radar tab |

## Running it

Opening `index.html` straight from your files won't load the Radar, because browsers block that. Serve the folder instead:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Where your data lives

- **Notion** holds your companies, people, touches and pitches, in four tables on the private page "Sales Hub – Leadership Dialogues 2027". Edit them in the Hub or in Notion: the Hub picks up Notion edits when you open it, come back to it, or press **Refresh**. Keep the **Hub ID** and **Hub data** columns: the Hub uses them to match records.
- **Claude** (the artifact's database) holds Radar ticks, settings and the Dates tab.
- **Run from this project**, the Hub can't reach Notion or Claude, so changes stay in that browser only.

The first time the Hub saves to Notion, Claude asks you to allow it. If Notion needs reconnecting, the Hub says so, keeps your change on the device, and sends it when you press Refresh.

## Desktop app

In the Claude desktop app, the Hub's footer shows **Install on this computer**. The app opens in its own window, always runs the latest version, and uses the same Notion data.

The "Pitch scripts" buttons link to a separate Claude artifact, which opens only for you while you're signed in to Claude.

## Keeping it in sync with the artifact

The artifact in Claude is the main copy. The Radar list there refreshes every two days; this project only changes when you sync it. To sync, ask Claude Code to "update the repo from the Sponsorship Sales Hub artifact". It will:

1. Find the artifact and compare its files with the ones here.
2. Download `index.html` and `radar.json` and check they match the live version exactly.
3. Open the app in a browser, check every tab loads without errors, then commit and push.
