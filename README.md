# Sponsorship Sales Hub

My own sales hub for selling sponsorship of Leadership Dialogues @ Bath 2027, a leadership event at The Forum, Bath, on 13 April 2027.

Each morning it tells me three things: who to message, who to follow up, and whether I'm on track.

## Why I made it

I contact small and medium-sized businesses, mostly on LinkedIn, and follow each one up to eight times. My lists, messages, notes and deadlines were spread across different apps. I wanted one place that shows me what to do next.

I built it with Claude. I described what I needed, Claude wrote the code, and I tested every change.

## The five tabs

### Today
What to do now. The next three tasks, a goal ring for the day, my to-dos and the week from Monday to Friday. It also flags anyone I haven't spoken to in a week.

### Leads
Everyone I'm talking to and where each conversation is up to. It also holds the Radar (companies that could be a good fit), Companies and People.

### Pitches
My messages. Pitch Studio helps me write a message for a company in my own words. My saved pitches show which ones get replies.

### Packages
What we sell. The packages side by side, a builder for custom packages, ideas for sponsoring one moment of the day, and a page for my working notes.

### Me
My time and plans: hours worked, key dates, a library of files, weekly tasks and the plan for the event day.

## The packages

| Package | Price (+ VAT) |
|---|---|
| Gold | £3,000 |
| Silver | £1,500 |
| Bronze | £500 |
| Exhibitor | £200 |

Deadlines: sponsors by 8 February 2027, exhibitors by 31 March 2027.

## How to open it

The main copy runs inside Claude. To open this copy on your computer:

```bash
python3 -m http.server 8000
```

Then go to http://localhost:8000. Outside Claude, your changes are saved in your browser only, and Pitch Studio doesn't work.

## What's in this folder

- `index.html`: the whole app in one page
- `radar.json`: the list of companies on the Radar

## Privacy

This repository is public, so it doesn't include any contact names, LinkedIn links, conversations or personal notes. The Working notes and Own a moment pages start blank here. All of that stays in my private copy in Claude.

## Keeping it up to date

The Claude copy is the main one. To update this repository, ask Claude to "update the Sales Hub on GitHub". Claude copies the latest version, removes anything private and opens a pull request for me to merge.
