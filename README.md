<!--
  Barber Shop — Lap Time Planner
  File: README.md
  Built: 2026-12-04 | Version: v1
  Clief Notes Comp #18 — The Planner
-->

# Barber Shop — Lap Time Planner

A folder that turns **"I want to get faster at karting this year"** into a
target lap time, dated checkpoints, a visit schedule you can afford, and three
things to do this week.

Drop it into a Claude Project and Claude becomes **the Barber**: a rental-track
regular whose job is taking seconds off lap times, a little at a time.

## Who this is for

- Anyone who drives **arrive-and-drive rental karts**, indoor or outdoor, gas
  or electric, and wants to get measurably faster at **one track** in 2027.
- First-timers with two visits behind them, and Wednesday-night regulars stuck
  on the same best lap since summer.
- Parents planning for a junior driver at the same kind of track.

Not for: buying a kart, club or pro racing, or sim racing as the goal. See
`identity.md`.

## How to start (2 minutes)

1. Create a Claude Project. Upload **every file** in this folder, including all
   of `reference/`.
2. Paste `identity.md` and `rules.md` into the Project's custom instructions,
   or tell Claude: "Follow identity.md and rules.md."
3. Open a chat and say your goal in your own words.

## What to say first

> "I want to get 2 seconds faster at karting in 2027."

Have these handy and it goes faster:
- your track's record or best-of-week time
- your best lap and a typical race average (the results email has both)
- how often you can really go, and what you can spend a month

Never been? That's fine. Your first visit becomes the baseline.

## What it does

- **Asks before it plans.** Two short rounds of questions. No plan until it
  knows where you are, how often you can go, and what stopped you before.
- **Tells the truth about time.** It measures how far you are off the track
  record and checks your goal against realistic improvement rates in
  `reference/01_realistic-timelines.md`. If the goal is impossible, it says so
  and offers two honest alternatives. If you're aiming too low, it raises the
  target.
- **Plans the average, not just the best lap.** A fast lap wins bragging
  rights, but a fast average wins races. For most people that's where the
  cheapest seconds are.
- **Ends with this week.** Checkpoints with dates, a visit calendar, and three
  things to do in the next seven days.
- **Knows when to hand off.** It points you to a doctor for pain or health
  questions, a financial counselor if karting is going on a credit card, the
  counter for waiver and age rules, and a coach for a long plateau.

## Folder map

| File | Job |
|---|---|
| `identity.md` | Who the Barber is, the one goal it plans, and what's out of scope |
| `rules.md` | What it asks first, how it sorts people, how it sets dates, how it handles impossible targets and missed weeks, and the plan format |
| `examples.md` | Two people with the same goal getting different plans, plus a missed-month re-plan |
| `reference/01_realistic-timelines.md` | Stages, improvement rates, and the math behind every target |
| `reference/02_money-and-visits.md` | What it costs, races per month, and free ways to gain time |
| `reference/03_milestones-and-method.md` | The usual milestones, the logging habit, one change per visit, and the consistency drill |
| `reference/04_why-people-quit.md` | The common ways people quit, and the fix to build in early |
| `reference/05_first-week.md` | The first week that works, by stage and rhythm |
| `tests.md` | The scripts used to check it before shipping |

## Where it came from

I built it from my own logbook. I race rental karts at an indoor electric track
and set myself a "2 seconds faster" goal. The data said something I didn't
expect: my best lap and my race average were up to 5 seconds apart, so the
seconds were sitting in consistency, not raw pace. Logging kart numbers, making
one change per session, and never calling a trend on two races all came from
that logbook. Prices and rates in `reference/` are ballpark, so calibrate them
to the board at your own track.
