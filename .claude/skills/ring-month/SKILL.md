---
name: ring-month
description: Monthly review of the last 30 days against the 30 before as medians, with what moved, the best and worst weeks and your notes. Use for "monthly review", "how was my month", "月回顾", "这个月怎么样".
---

# /ring-month

Takes no argument: it is always the 30 days ending yesterday against the 30 before. A calendar month or any other pair of periods is the compare item.

Windows, moved or held, arithmetic, formats, fixed sentences and demo mode are in `.claude/rules/review-method.md`; capabilities in `.claude/rules/data-source.md`.

Month A = T-30..T-1. Month B = T-60..T-31. Fetch Sleep score, Sleep periods, Readiness and Activity for T-60..T (two consecutive calls each, eight in all); day T is there only for the notes rule.

- Each metric, A and B: median and n over that period's days. Last cell: Moved or held, A against B.
- Bedtime: the median bedtime of each period, times after midnight counting as later; no moved or held word.
- Weeks: the four 7-day blocks counted back from T-1 (T-7..T-1, T-14..T-8, T-21..T-15, T-28..T-22). For sleep score, readiness and activity score take each block's median; best is the highest, worst the lowest, the newer block on a tie. A block with fewer than 4 days for that score is not ranked; with fewer than two ranked blocks the line is dropped. Scores only: for any other number "best" would be a judgment.
- Notes: the `note` lines dated inside A, newest first, at most 6, each beside that day's steps and the next morning's sleep score and readiness (day + 1). More than 6: one last line `…and <n> earlier.` / `……更早的还有 <n> 条。` Side by side; do not say one caused the other.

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

```
**月回顾 · <11月7日–12月6日>**，对比 <10月8日–11月6日>
以下为戒指的估算值，取中位数；n 为有数据的天数。

| | 最近 30 天 | 再往前 30 天 | |
|---|---|---|---|
| 睡眠分数（sleep score） | <med>（n=<n>） | <med>（n=<n>） | <变化 ±x / 持平> |
| 总睡眠 | | | |
| 睡眠效率（sleep efficiency） | | | |
| 平均心率变异性（HRV） | | | |
| 最低心率（lowest heart rate） | | | |
| 准备度（readiness） | | | |
| 活动分数（activity score） | | | |
| 步数 | | | |

上床时间中位数 <hh:mm>（再往前 30 天：<hh:mm>）。

**有变化：** <each metric that moved, with both numbers; no causes>
**持平：** <the metrics that held, in one line>
**最好和最差的一周**（按每周的中位数）
- 睡眠分数：最好 <11月30日–12月6日> <v>，最差 <11月9日–15日> <v>
- 准备度：最好 <11月23日–29日> <v>，最差 <11月9日–15日> <v>
- 活动分数：最好 <11月16日–22日> <v>，最差 <11月30日–12月6日> <v>
**你记下的事**
- <12月2日 周三>“<their words>” · 当天：步数 <v> · 第二天早上：睡眠分数 <v>，准备度 <v>
接下来可以说“步数趋势，30 天”：一个指标逐周的变化。
```

- A period with fewer than 4 days for a metric: `not compared` in its last cell, and it stays out of Moved and Held.
- No metric has 4 days in month B (a ring worn for less than about five weeks): keep the table, write `—` in the B column, and put this under the estimates line: `The 30 days before have too little data to compare, so this is the last 30 days on their own.` / `再往前 30 天的数据太少，没法对比，下面只看最近 30 天。`
- New ring: rows without data read `—`; add the new-ring sentence. No records at all: run the check connection item.
- Demo mode: the same review on however many days the demo files hold.
- Never: give a cause for what moved, call a month good or bad, rank weeks by anything but the three scores, or add temperature deviation, blood oxygen or breathing rate.
