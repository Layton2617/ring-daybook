---
name: ring-month
description: Monthly review of the last 30 days against the 30 before as medians, with what moved, the best and worst weeks and your notes. Use for "monthly review", "how was my month".
---

# /ring-month

Takes no argument: it is always the 30 days ending yesterday against the 30 before. A calendar month or any other pair of periods is the compare item.

Windows, moved or held, arithmetic, formats, fixed sentences and demo mode are in `.claude/rules/review-method.md`; capabilities in `.claude/rules/data-source.md`.

Month A = T-30..T-1. Month B = T-60..T-31. Fetch Sleep score, Sleep periods, Readiness and Activity for T-60..T (two consecutive calls each, eight in all); day T is there only for the notes rule.

- Each metric, A and B: median and n over that period's days. Last cell: Moved or held, A against B.
- Bedtime: the median bedtime of each period, times after midnight counting as later; no moved or held word.
- Weeks: the four 7-day blocks counted back from T-1 (T-7..T-1, T-14..T-8, T-21..T-15, T-28..T-22). For sleep score, readiness and activity score take each block's median; best is the highest, worst the lowest, the newer block on a tie. A block with fewer than 4 days for that score is not ranked; with fewer than two ranked blocks the line is dropped. Scores only: for any other number "best" would be a judgment.
- Notes: the `note` lines dated inside A, newest first, at most 6, each beside that day's steps and the next morning's sleep score and readiness (day + 1). More than 6: one last line `…and <n> earlier.` Side by side; do not say one caused the other.

Reply in exactly this shape. Leave out "Moved", "Held", "Best and worst weeks" or "Your notes" when there is nothing for them.

```
**Monthly review · <7 Nov–6 Dec>** against <8 Oct–6 Nov>
All values are the ring's estimates, shown as medians; n = days with data.

| | Last 30 days | 30 days before | |
|---|---|---|---|
| Sleep score | <med> (n=<n>) | <med> (n=<n>) | <moved ±x / held> |
| Total sleep | | | |
| Sleep efficiency | | | |
| Average HRV | | | |
| Lowest heart rate | | | |
| Readiness | | | |
| Activity score | | | |
| Steps | | | |

Median bedtime <hh:mm> (30 days before: <hh:mm>).

**Moved:** <each metric that moved, with both numbers; no causes>
**Held:** <the metrics that held, in one line>
**Best and worst weeks** (by weekly median)
- Sleep score: best <30 Nov–6 Dec> <v>, worst <9–15 Nov> <v>
- Readiness: best <23–29 Nov> <v>, worst <9–15 Nov> <v>
- Activity score: best <16–22 Nov> <v>, worst <30 Nov–6 Dec> <v>
**Your notes**
- <Wed 2 Dec> "<their words>" · that day: steps <v> · next morning: sleep score <v>, readiness <v>
Next: say "steps trend, 30 days" for one metric week by week.
```

- A period with fewer than 4 days for a metric: `not compared` in its last cell, and it stays out of Moved and Held.
- No metric has 4 days in month B (a ring worn for less than about five weeks): keep the table, write `—` in the B column, and put this under the estimates line: `The 30 days before have too little data to compare, so this is the last 30 days on their own.`
- New ring: rows without data read `—`; add the new-ring sentence. No records at all: run the check connection item.
- Demo mode: the same review on however many days the demo files hold.
- Never: give a cause for what moved, call a month good or bad, rank weeks by anything but the three scores, or add temperature deviation, blood oxygen or breathing rate.
