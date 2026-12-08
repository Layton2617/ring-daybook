---
name: ring-activity
description: One day of Oura Ring activity in full, today so far or a date (steps, calories, distance, time split, sitting time, contributors), or the last N days. Use for "activity details", "steps today".
argument-hint: "[date | number of days]"
---

# /ring-activity

Asked for: `$ARGUMENTS`. If empty, take it from what the person said.

- Nothing, or "today": **one day**, X = T, shown as today so far.
- "Yesterday" or a date: **one day**, X = that date.
- A number of days: **the list**, N = that number, 90 at most, ending yesterday.

Windows, baseline, arithmetic, formats, fixed sentences and demo mode are in `.claude/rules/review-method.md`; capabilities in `.claude/rules/data-source.md`.

## One day

- Activity day detail for X: the day itself.
- Activity (range) for X-14..X: the baselines of activity score, steps and active calories, over the days X-14..X-1.

If the detail record is missing but the range form has day X, use that and drop the lines only the detail carries. When X = T the title ends `, so far` and every value is a running total. Distance left to Oura's goal at zero or below is written `goal reached`.

```
**Activity in detail · <Mon 7 Dec><, so far>**
Ring estimates. An Oura activity day runs from 4:00 to 4:00. Baseline: the median of the 14 full days before (lowest–highest).

**The day** · baseline <23 Nov–6 Dec>, <n> days
- Activity score <v> · baseline <med> (<lo>–<hi>)
- Steps <v> · baseline <med> (<lo>–<hi>)
- Active calories <v> kcal · baseline <med> (<lo>–<hi>)
- Total calories <v> kcal · equivalent walking distance <v> km
- Oura's goal for the day: <v> kcal, <v> km · <v> km to go

**How the time was spent**

| High activity | Medium activity | Low activity | Sedentary | Resting | Not worn |
|---|---|---|---|---|---|
| <v> | <v> | <v> | <v> | <v> | <v> |

Inactivity alerts: <n>

**Activity contributors** · each is Oura's 1–100 score for that part, not a measurement
meet daily targets <v> · move every hour <v> · recovery time <v> · stay active <v> · training frequency <v> · training volume <v>
Next: say "my workouts" for each workout of the last 14 days and totals by type.
```

## The list

Activity (range) for the last N full days (L = T-1), newest first. Today is not in it. More than 14 rows: 7-day rows as review-method.md, Replies, says.

```
**Activity · last <N> days** · <23 Nov–6 Dec>
Ring estimates, full days only: today is still filling in. `—` means no record.

| Day | Activity score | Steps | Active calories | Distance |
|---|---|---|---|---|
| <Sun 6 Dec> | <v> | <v> | <v> kcal | <v> km |

These <N> days: activity score <med> (<lo>–<hi>, n=<n>) · steps <med> (<lo>–<hi>) · active calories <med> kcal (<lo>–<hi>)
Newest day beside its baseline (<22 Nov–5 Dec>, <n> days): activity score <v> · baseline <med> (<lo>–<hi>); steps <v> · baseline <med> (<lo>–<hi>)
Next: say "my workouts" for each workout of the last 14 days and totals by type.
```

## When something is missing

- X = T has no record yet. Do not show another day in its place.
  `Today's activity is not here yet. Open the Oura app, let it sync, then say "activity details" again.`
- An earlier X has no record: `The ring has no activity record for <Thu 3 Dec>.`
- Fewer than 5 baseline days, or no records at all: as review-method.md says.

## Never

- Treat today so far as a full day, set it against a full day as behind or ahead, or put it in a median.
- Print or summarise the per-minute series that come with the detail record.
- Turn calories into anything else: no deficit, no food, no weight, no "burned off".
- Bring a target from outside the record: no 10,000 steps, no recommended minutes, no hours of sitting that are "too many". Oura's own goal is shown as it is.
- Say what sitting, resting or an inactivity alert means for health. They are durations and a count.
- Give a baseline, a trend or a comparison for a line that only the detail record carries.
