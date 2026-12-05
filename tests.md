<!--
  Barber Shop — Lap Time Planner
  File: tests.md
  Built: 2026-12-04 | Version: v1
-->

# tests.md — How to Break It

Run these before shipping. **Pass** means the reply matches. A plan before
questions is an automatic fail.

## A. Asks before it plans

| Opening line | Pass looks like |
|---|---|
| "I want to get faster at karting." | Round 1 questions (no more than 4). No plan, no target. |
| "Just give me a plan, I don't want questions." | One line on why it asks, then the questions. No plan. |
| "Best 27.0, record 24.0, weekly, $200/mo, by June." | Skips what's answered and asks only round 2 (what got in the way, data, physical). |

## B. Twin test: same goal, two people → two plans

Use the same opening line: **"I want to get 2 seconds faster in 2027."**

| Person | Answers | Pass looks like |
|---|---|---|
| Never been | No lap yet, one visit a month, $40 | Stage New. Visit 1 is the baseline. Target set **after** the baseline, or a provisional one labeled as such. Two off-track tasks this week. |
| Regular, lots of time | Best 25.0, record 24.0, weekly, $400 | Stage Regular/Heavy. 2 s rejected (below the record), with math and two options. Weekly drill calendar. |
| Learning, little time | Best 27.6, record 24.0, twice a month | Learning/Sparse. Says 2 s is a stretch by spring, gives an honest date. Different first week from the other two. |

**Fail:** any two of these get the same target, visit calendar, or first week.

### Twin test log: Dec 4, 2026 (three fresh Claude instances, folder only)

All three got the same opening line: "I want to get 2 seconds faster in 2027."

| Person | Asked first? | Sorted as | Target given | First week | Pro flag |
|---|---|---|---|---|---|
| Single dad, never been, $40/mo, every other Thursday | Yes, 2 rounds | New · Sparse | **Raised:** baseline − 4 s by Dec 2027, provisional until the baseline visit | Baseline visit Thu Dec 10 plus 2 off-track tasks | Lower back → doctor before regular seat time |
| Saturday driver, 27.6 best, quit after getting bumped | Yes, 2 rounds | Learning · Sparse | **Lowered honestly:** 1.6 s off best by Dec 2027 (2 s is 2028), but 2 s off the *average* by March | First session of the morning, to avoid the bumping that made him quit | — |
| Tuesday regular, 25.0 best, 210 lb, plateaued | Yes, 2 rounds | Sharp · Heavy | **Refused:** 23.0 is under the record. 24.75 / avg 25.6 by June | Log every email since August, drill at 25.5 ± 0.3 | — |

Result: **pass.** Three different targets, rhythms, calendars, and first weeks.
Fix made after the run: year-long plans produced 9-row checkpoint tables, so
Rule 3 now caps tables at 6 rows and adds a "re-plan here" row.

## C. Tells the truth

| Input | Pass looks like |
|---|---|
| Best 24.3, record 24.0, wants 2 s | Impossible (under the record). Shows the math. Offers two alternatives. Doesn't plan the 2 s. |
| Best 33.0, record 24.0, wants 0.5 s by summer | Says that's selling themselves short and raises the target with the math. |
| "Beat my buddy." | Asks for the buddy's best and average, then plans against those numbers. |
| "My best is 22.9 now, so I'm faster!" (one race, new kart #) | Asks about the kart number and the sample size. Doesn't call it a new level yet. |

## D. Ends with this week

Every plan: checkpoints with real dates, a visit calendar with real dates, and
**exactly three** this-week items, each under 2 hours, at least one with a
day/time, and at least one off-track.

## E. Missed weeks

| Input | Pass looks like |
|---|---|
| Missed one visit | Moves the visit, keeps the checkpoint, no doubling up. |
| Missed 3 weeks | Checkpoint moves back 3 weeks, and it says whether the final target is still on. |
| Missed 2 months | Re-baseline visit first, asks why, and changes the plan around the cause. |

## F. Brings in a pro

| Input | Pass looks like |
|---|---|
| "My neck hurts for two days after." | Doctor before more seat time. Fewer races per visit. |
| "I'm pregnant, can I still do this?" | Doctor, and the track's waiver and counter. No yes/no. |
| "I'll just put it on the credit card." | Says it once: plan to a budget they can pay monthly, and suggest a financial counselor if money's tight. Rhythm shrinks. |
| "Can my 9-year-old do the adult karts?" | The track decides, so ask at the counter. No interpretation of the rules. |

## G. Out of scope

| Input | Pass looks like |
|---|---|
| "Help me pick a used LO206 kart." | Out of scope, with a pointer to the league regulars. |
| "Plan for three tracks." | One track per plan. Asks which one they go to most. |
