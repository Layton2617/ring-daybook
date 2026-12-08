---
name: ring-trends
description: Trend of one ring metric over 14, 30 or 90 days, as weekly medians, the highest and lowest day and whether it moved. Use for "steps trend, 30 days", "HRV trend", "sleep score trend, 90 days".
argument-hint: "[metric] [14 | 30 | 90 days]"
---

# /ring-trends

Request: `$ARGUMENTS` (or what the person said).

- Metric: one from the table. "sleep" alone is sleep score, "activity" alone is activity score, "heart rate" alone is lowest heart rate during sleep, "calories" is active calories.
- Days N: 14, 30 or 90. None given: 30. Another number: the next of the three above it (over 90: 90), said in the title.
- No metric: steps (the menu's own phrase). Under the title add one line: `Other metrics: say "<metric> trend, 30 days" with sleep score, total sleep, sleep efficiency, bedtime, HRV, lowest heart rate, readiness, temperature deviation, activity score, active calories, distance or blood oxygen.`

Windows, moved or held, arithmetic, formats, fixed sentences and demo mode are in `.claude/rules/review-method.md`; capabilities in `.claude/rules/data-source.md`.

| Metric | Capability |
|---|---|
| sleep score | Sleep score |
| total sleep, sleep efficiency, average HRV, lowest heart rate, bedtime | Sleep periods |
| readiness, temperature deviation | Readiness |
| activity score, steps, active calories, distance | Activity |
| blood oxygen (nightly average) | Blood oxygen |

Fetch that one capability for T-N..T-1, in consecutive calls where N is longer than one call allows.

- Rows: 7-day blocks counted back from T-1, newest first; the oldest row is the days left over (2 of 30, 6 of 90). Each row: median, lowest–highest, n. A block with no value reads `—`.
- Whole period: median, lowest–highest, n.
- Highest and lowest day: date and value, the newer day on a tie. For bedtime the words are latest and earliest, times after midnight counting as later.
- Direction: Moved or held between the newest 7 days (T-7..T-1) and the oldest 7 (T-N..T-N+6). A metric with no size there (bedtime, temperature deviation, active calories, distance, blood oxygen) shows both medians and no word.

Reply in exactly this shape.

```
**Trend · <steps> · <7 Nov–6 Dec>** (<30> days)
Ring estimates. Weekly medians, newest week first; n = days with data.

| Week | Median | Lowest–highest | n |
|---|---|---|---|
| <30 Nov–6 Dec> | <8,300> | <6,100–11,900> | <7> |
| <23–29 Nov> | | | |

- Whole period: median <v> (<lo>–<hi>), n=<n>
- Highest day: <Thu 3 Dec>, <v>
- Lowest day: <Fri 27 Nov>, <v>
- Newest 7 days against the oldest 7: <med> (n=<n>) against <med> (n=<n>) · <moved ±x | held | not enough to compare>
Next: say "sleeping heart rate" for your heart rate and HRV during sleep, night by night.
```

- Fewer than 4 values in the newest 7 days or in the oldest 7 (a ring worn for less than N days): `not enough to compare`. The rows still show what there is.
- No value in the whole window: the "nothing in the window" sentence with the metric's name; for blood oxygen add the reasons from its Failures row. A call refused for its scope: the not-granted sentence.
- A number read one night or one day at a time (deep, REM and light sleep, sleep latency, time in bed, breathing rate, average sleeping heart rate; sitting time and the rest of the activity time split, any contributor) has no trend: `<Deep sleep> is read one night at a time, so it has no trend. Say "sleep details" for last night's.` For an activity or readiness number the phrase is "activity details" or "readiness details".
- Workouts: say "my workouts" instead. Daytime heart rate and anything under Not supported: the fixed sentences.
- More than one metric asked for: do the first and offer the next as the next-step line.
- Demo mode: the same on however many days the demo files hold.
- Never: call a direction better, worse, improving or declining; say why it moved, what comes next, or whether the level is normal; put an adjective on HRV, heart rate, blood oxygen or temperature deviation; show the sizes used.
