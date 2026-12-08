---
name: ring-week
description: Weekly review of the last 7 days against the 7 before as medians, with the week's workouts, your notes and one focus for the coming week. Use for "weekly review", "how was my week".
---

# /ring-week

Takes no argument: it is always the 7 days ending yesterday against the 7 before. Any other pair of periods is the compare item.

Windows, moved or held, arithmetic, formats, fixed sentences and demo mode are in `.claude/rules/review-method.md`; capabilities in `.claude/rules/data-source.md`.

Week A = T-7..T-1. Week B = T-14..T-8. Fetch Sleep score, Sleep periods, Readiness, Activity and Workouts for T-14..T; day T is there only for the notes rule.

- Each metric, week A and week B: median and n over that week's days. Last cell: Moved or held, A against B.
- Bedtime range: earliest to latest bedtime of the week.
- Workouts: for each week, how many and total minutes (end minus start); no moved or held word. Week A's are also listed, oldest first: day, activity in plain words in the reply language, length, intensity as recorded (easy, moderate, hard), calories, distance. More than 8: the 8 longest, then `and <n> more`.
- Notes: for every `note` line dated inside A, show that day's activity and the following morning's sleep and readiness (day + 1). Set them side by side; do not say one caused the other.
- Last focus: if the profile has a weekly focus, state a count when the records can count it (`bedtime before 23:30 on 4 of 7 nights`, over week A's nights as in the table), otherwise ask how it went.
- Propose ONE focus for the coming week: an ordinary habit tied to their goal and to what moved or held in bedtime, total sleep, steps, workouts or activity; never to HRV or heart rate, and never offered as a way to change either. If they reword it into something the Boundaries exclude (a weight or calorie target, fasting, a supplement or medication, a symptom to watch), say you cannot track that, offer the habit again, and do not write it. When they agree or reword it, append `- <T> weekly focus: <their wording>` to `notes/notes.md` and set `weekly focus` in the profile. If they want none, write `weekly focus: none` so the review's date is still on record.

Reply in exactly this shape. Leave out "Workouts", "Your notes" or "Last focus" when there is nothing for them.

```
**Weekly review · <30 Nov–6 Dec>** against <23–29 Nov>
All values are the ring's estimates, shown as medians; n = days with data.

| | Last 7 days | 7 days before | |
|---|---|---|---|
| Sleep score | <med> (n=<n>) | <med> (n=<n>) | <moved ±x / held> |
| Total sleep | | | |
| Sleep efficiency | | | |
| Average HRV | | | |
| Lowest heart rate | | | |
| Readiness | | | |
| Activity score | | | |
| Steps | | | |

Bedtime ranged <hh:mm>–<hh:mm> (7 days before: <hh:mm>–<hh:mm>). Workouts: <count>, <minutes> min (7 days before: <count>, <minutes> min).

**Moved:** <each metric that moved, with both numbers; no causes>
**Held:** <the metrics that held, in one line>
**Workouts · last 7 days**
- <Tue 1 Dec> · <running> · <45 min> · <moderate> · <410 kcal> · <7.2 km>
**Your notes**
- <Wed 2 Dec> "<their words>" · that day: activity score <v>, steps <v> · next morning: sleep score <v>, total sleep <v>, readiness <v>
**Last focus:** "<focus>": <count, or the question>
**Focus for the coming week:** <one habit>. Does that work, or would you pick something else?
```

- A week with fewer than 4 days for a metric: `not compared` in its last cell, and it stays out of Moved and Held.
- New ring: rows without data read `—`; add the new-ring sentence and propose no focus. No records at all: run the check connection item.
- Workouts refused for its scope while the rest answers: leave the workouts sentence and section out, finish the review, and put the not-granted sentence (<workouts>) before the focus line. No workouts in a week is `0`, not a failure.
- The reply ends with the focus question, so it carries no next-step line. Once the focus is settled, end with `Next: say "compare weekdays and weekends" for the same numbers split by day of the week.`
- Demo mode: the same review; a focus is proposed and nothing is saved. `In the demo nothing is saved.` is the last line, after the focus question.
- Never: give a cause for what moved, call a week good or bad, or write a health-worded focus into `notes/`.
