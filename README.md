# Sponsorship Sales Hub

A personal sales hub for one person selling event sponsorship. It answers three questions every working day: who do I message today, where is each conversation up to, and am I on track for the deadline?

It was built for the sponsorship campaign of Leadership Dialogues @ Bath 2027 (13 April 2027, The Forum, Bath), selling to small and medium-sized businesses and regional employers.

## Why I built it

Sponsorship sales for a student-run event happen in a short window, mostly on LinkedIn, with up to eight touches per company spread over three weeks. The to-do list, the conversations, the pitches and the targets all lived in different places, and no single view showed whether I was on pace for the sponsor deadline (8 February 2027) or the exhibitor deadline (31 March 2027). Seeing everything in one place matters to me, so I built a hub that does.

## What it does

Five tabs, each with smaller pages inside, so the main screen stays simple.

- **Today**: the next three things to do, a daily goal ring, days left to each deadline, my to-dos and ideas, and a Monday to Friday view of the week. It shows this week's 25 new people to contact and warns me about any conversation that has gone quiet for seven working days.
- **Leads**: every conversation in a one-line table or a board, with up to eight touches logged and which one got the reply. Inside: **Radar** (prospects scored for fit and refreshed weekly), **Companies** and **People**.
- **Pitches**: **Pitch Studio**, a chat with Claude that knows the event and my voice and suggests who to pitch next, plus my **Saved pitches** with send and reply counts.
- **Packages**: the tiers side by side in a table I can edit, and a drag-and-drop builder for custom packages. Inside: **Own a moment**, a page for selling single moments of the day such as the coffee break or lunch, and **Working notes**, a page I type in for package work that is still open.
- **Me**: **Hours** (time tracker with a weekly limit), **Dates**, **Library**, **Weekly tasks** and **The day** (the draft running order and themes).
- **Shape an offer** and **Weekly report**: helpers for tailored proposals and the Friday update.

## Rules worth knowing

| Rule | How it works |
|---|---|
| Packages | Gold £3,000, Silver £1,500, Bronze £500, Exhibitor £200, all + VAT. They are flexible: if a company wants to pay less, offer fewer benefits rather than a discount, and check with the team first. |
| Follow-up cadence | Up to eight touches over three weeks, counted from the first warm-up. Each touch is logged with its outcome, so you can see which one got the reply. |
| Cut-off for new sponsor cadences | New Bronze or Silver sequences start by Friday 22 January. From 25 January, new conversations lead with the Exhibitor package, so every sponsor sequence ends before 8 February. |
| Targets | Sponsors, exhibitors, reply, meeting and close rates are working assumptions, editable in the Hub. |
| Break | 21 December to 3 January has no targets or follow-ups; anything due falls to the next working week. |
| Quiet leads | A conversation with no touch for seven working days is flagged on Today. Days in the break don't count. |
| Weekly hours limit | 20 hours by default, editable. Time spent in the hub is logged automatically. |

## How it is built

One HTML page with plain JavaScript, no framework and no build step.

- `index.html`: the whole app, its layout, styles and code
- `radar.json`: the prospect list shown on the Radar and Companies pages

The app is written as a Claude artifact and uses what Claude offers when it runs there:

- the artifact's own database for settings, dates, hours, ideas, packages, notes and the library
- a Notion connection for companies, people, touches and pitches, so the CRM lives in Notion too
- Claude for the Pitch Studio chat, with web search

Outside Claude, none of those exist, so the app saves everything to the browser's `localStorage` instead.

## Run it

Opening `index.html` straight from your files won't load the Radar, because browsers block that. Serve the folder instead:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Tested, and not tested

- **Checked**: every update is copied from the live artifact and checked against its fingerprint. Only the privacy changes above differ, and the page code is checked to still parse.
- **Not tested**: there are no automated tests. Run outside Claude, the Pitch Studio, Notion sync and Library uploads do not work.
- **Estimates**: targets and rates are planning guesses, not agreed figures.

## Privacy

This repository is public, so it holds only the app and the company list. Before each update:

- `radar.json` loses every contact name, role, LinkedIn link, personal-touch note and private note.
- The **Working notes** and **Own a moment** pages start blank here. My own notes stay in the Hub.

None of my logged leads, conversations or pitches are in it. Those stay in Claude and Notion, which only I can open.

## Keeping it in sync with the artifact

The artifact in Claude is the main copy, and its Radar refreshes every week. To sync, ask Claude to "update the Sales Hub on GitHub". It will:

1. Download the live `index.html` and `radar.json` and check they match the artifact exactly.
2. Remove the contact fields and notes from `radar.json`, and blank the seeded Working notes and Own a moment pages.
3. Commit the changes on a branch and open a pull request.
