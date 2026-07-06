# Paradise Run · Live Command Center

Single-file static app. No build, no dependencies, no API keys.

## Deploy to Vercel (2 minutes)
**Option A — drag & drop:** vercel.com → Add New → Project → drag this folder in.
**Option B — CLI:** `npx vercel --prod` from inside this folder.

## What's live in it
- Countdown to the 9 AM · July 11 gate + auto-detects which trip day it is
- Per-stop: **Navigate** (Google Maps driving directions), **Earth** (Google Earth flyover), map pin
- Per-day: one-tap full-leg route opened in Google Maps with all waypoints
- Live weather at every stop + a Weather tab for all 8 anchors (Open-Meteo, free, no key)
- Per-day to-do lists (add/check/delete) — saved on the phone via localStorage
- Scavenger hunts + both bingo boards — progress saved
- Editable TN instructional-day log — saved, printable
- Lifelines: 511s, WYDOT, InciWeb, HAB.mt.gov, NPS pages

Everything saves to the phone it's opened on (localStorage), so each kid's phone keeps its own bingo board.
