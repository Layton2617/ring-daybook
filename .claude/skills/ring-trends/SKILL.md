---
name: ring-trends
description: Trend of one ring metric over 14, 30 or 90 days, as weekly medians, the highest and lowest day and whether it moved. Use for "steps trend, 30 days", "HRV trend", "sleep score trend, 90 days", "步数趋势，30 天", "睡眠分数趋势".
argument-hint: "[metric] [14 | 30 | 90 days]"
---

# /ring-trends

Request: `$ARGUMENTS` (or what the person said).

- Metric: one from the table. "sleep" alone is sleep score, "activity" alone is activity score, "heart rate" alone is lowest heart rate during sleep, "calories" is active calories.
- Days N: 14, 30 or 90. None given: 30. Another number: the next of the three above it (over 90: 90), said in the title.
- No metric: steps (the menu's own phrase). Under the title add one line: `Other metrics: say "<metric> trend, 30 days" with sleep score, total sleep, sleep efficiency, bedtime, HRV, lowest heart rate, readiness, temperature deviation, activity score, active calories, distance or blood oxygen.` / `其他指标：说“<指标>趋势，30 天”，可选睡眠分数、总睡眠、睡眠效率、上床时间、心率变异性、最低心率、准备度、体温偏差、活动分数、活动消耗、距离、血氧。`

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
- Highest and lowest day: date and value, the newer day on a tie. For bedtime the words are latest and earliest (最晚 / 最早), times after midnight counting as later.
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

```
**趋势 · <步数> · <11月7日–12月6日>**（<30> 天）
戒指的估算值。按周取中位数，最近的一周在最上面；n 为有数据的天数。

| 周 | 中位数 | 最低–最高 | n |
|---|---|---|---|
| <11月30日–12月6日> | <8,300> | <6,100–11,900> | <7> |
| <11月23日–29日> | | | |

- 整段时间：中位数 <v>（<lo>–<hi>），n=<n>
- 最高的一天：<12月3日 周四>，<v>
- 最低的一天：<11月27日 周五>，<v>
- 最近 7 天对比最早 7 天：<med>（n=<n>）对比 <med>（n=<n>）· <变化 ±x | 持平 | 天数不够，不比较>
接下来可以说“睡眠心率”：每晚睡眠期间的心率和心率变异性。
```

- Fewer than 4 values in the newest 7 days or in the oldest 7 (a ring worn for less than N days): `not enough to compare`. The rows still show what there is.
- No value in the whole window: the "nothing in the window" sentence with the metric's name; for blood oxygen add the reasons from its Failures row. A call refused for its scope: the not-granted sentence.
- A number read one night or one day at a time (deep, REM and light sleep, sleep latency, time in bed, breathing rate, average sleeping heart rate; sitting time and the rest of the activity time split, any contributor) has no trend: `<Deep sleep> is read one night at a time, so it has no trend. Say "sleep details" for last night's.` / `<深睡>只能一晚一晚地读，所以没有趋势。说“睡眠详情”可以看昨晚的。` For an activity or readiness number the phrase is "activity details" / “活动详情” or "readiness details" / “准备度详情”.
- Workouts: say "my workouts" / “训练记录” instead. Daytime heart rate and anything under Not supported: the fixed sentences.
- More than one metric asked for: do the first and offer the next as the next-step line.
- Demo mode: the same on however many days the demo files hold.
- Never: call a direction better, worse, improving or declining; say why it moved, what comes next, or whether the level is normal; put an adjective on HRV, heart rate, blood oxygen or temperature deviation; show the sizes used.
