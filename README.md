# Plaud Automation

Daily Plaud workflow: pulls the day's Plaud recordings, splits them by device,
summarizes by project, posts a briefing, and appends a dated section to the
matching Notion project page.

Moved here from the `movie-picker` repo, where it was originally built.

## Contents

- `.claude/commands/plaud-daily.md` — the `/plaud-daily` command Claude runs
- `PLAUD.md` — setup notes and device map
- `scripts/plaud-daily.sh` — daily run script
- `scripts/format_transcript.py` — transcript formatting helper

## How it runs

A scheduled Claude routine runs `/plaud-daily` daily (~11 AM PT) with the
Plaud and Notion connectors attached, using this repository.
