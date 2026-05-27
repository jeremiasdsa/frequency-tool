# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this project is

A single-file browser tool (`Frequency_tool.html`) for university professors at UNIVEL to track attendance and student engagement from BigBlueButton (BBB) online class sessions. No build step, no server, no dependencies to install — open the HTML file directly in a browser.

## How to run

Open `Frequency_tool.html` directly in any modern browser. No server needed.

## Workflow (two-step file loading)

1. **Load the official roster** (`NomeRAFaltas.txt`) — tab-separated file with columns `Nome`, `RA`, `Faltas`. First row is a header, skipped during parsing.
2. **Load session data** (`.json` or `.txt`) exported from BigBlueButton's Learning Dashboard.

## Data formats

**Roster (`NomeRAFaltas.txt`):** Tab-separated, one student per line after the header. Columns: full name, RA (academic registration number), absence count.

**Session JSON:** BigBlueButton Learning Dashboard export. Top-level fields: `name`, `createdOn`, `endedOn` (Unix ms timestamps), `users` (object keyed by `userKey`), `screenshares` (array). Each user has `intIds` (sessions with `registeredOn`/`leftOn`), `webcams` (with `startedOn`/`stoppedOn`), `talk.totalTime`, `totalOfMessages`, `raiseHand` (array of timestamps), `reactions` (array), `isModerator`.

**Session TXT:** Pipe-delimited activity table with a metadata header. Fields parsed: session name, date, duration, moderators list, and participant activity rows.

## Student matching logic

Students often join BBB with informal names (e.g., "Guilherme Bochi" vs. official "GUILHERME VIEIRA BOCHI"). The tool resolves this with a three-tier fuzzy match in `findOfficialStudent()`:
1. Exact match (after Unicode normalization + lowercase)
2. Subset match — all words in the raw name appear in the official name
3. Levenshtein similarity ≥ 0.8

Unmatched participants are shown as "Visitante / Não Matriculado" (amber color). The `rawName` (as joined) vs `originalName` (official roster) distinction is preserved in the table.

## Engagement score formula

```
score = (messages × 0.5) + (handsRaised × 1.2) + (reactions × 0.3) + ((talkTime + cameraTime) / 60000 × 0.4)
```
Capped at 10. Presence percentage = `student.onlineTime / moderator.onlineTime × 100` (capped at 100%). The moderator with the longest online time sets the reference duration.

## Key global state

- `officialRoster` — array of `{originalName, normalizedName, ra}` from the roster file
- `currentData` — merged array of all students (official + unmatched visitors + moderator)
- `sessionLoaded` — boolean controlling which table columns show metrics vs. dashes
- `classTeacherDuration` — reference duration in ms (longest moderator online time)
