---
name: ring-activity
description: One day of Oura Ring activity in full, today so far or a date (steps, calories, distance, time split, sitting time, contributors), or the last N days. Use for "activity details", "steps today", "活动详情", "今天走了多少步", "久坐".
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

If the detail record is missing but the range form has day X, use that and drop the lines only the detail carries. When X = T the title ends `, so far` / `（到目前为止）` and every value is a running total. Distance left to Oura's goal at zero or below is written `goal reached` / `已达成`.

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

```
**活动详情 · <12月7日 周一><（到目前为止）>**
戒指的估算值。Oura 的活动日从凌晨 4:00 算到次日 4:00。个人基线（baseline）：此前 14 个完整日的中位数（最低–最高）。

**这一天** · 个人基线 <11月23日–12月6日>，<n> 天
- 活动分数（activity score）<v> · 个人基线 <med>（<lo>–<hi>）
- 步数 <v> · 个人基线 <med>（<lo>–<hi>）
- 活动消耗 <v> 千卡 · 个人基线 <med>（<lo>–<hi>）
- 总消耗 <v> 千卡 · 等效步行距离 <v> 公里
- Oura 给这一天定的目标：<v> 千卡、<v> 公里 · 还差 <v> 公里

**时间分配**

| 高强度活动 | 中等强度活动 | 低强度活动 | 久坐 | 休息 | 未佩戴 |
|---|---|---|---|---|---|
| <v> | <v> | <v> | <v> | <v> | <v> |

久坐提醒：<n> 次

**活动分数的贡献因子（contributor）** · 每一项是 Oura 给这一部分打的 1–100 分，不是测量值
达成每日目标 <v> · 每小时活动 <v> · 恢复时间 <v> · 保持活跃 <v> · 训练频率 <v> · 训练量 <v>
接下来可以说“训练记录”：最近 14 天的每次训练和按类型的汇总。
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

```
**活动 · 最近 <N> 天** · <11月23日–12月6日>
戒指的估算值，只列完整的日子：今天还在累计中。`—` 表示没有记录。

| 日期 | 活动分数（activity score） | 步数 | 活动消耗 | 距离 |
|---|---|---|---|---|
| <12月6日 周日> | <v> | <v> | <v> 千卡 | <v> 公里 |

这 <N> 天：活动分数 <med>（<lo>–<hi>，n=<n>）· 步数 <med>（<lo>–<hi>）· 活动消耗 <med> 千卡（<lo>–<hi>）
最新一天和它的个人基线（baseline，<11月22日–12月5日>，<n> 天）：活动分数 <v> · 个人基线 <med>（<lo>–<hi>）；步数 <v> · 个人基线 <med>（<lo>–<hi>）
接下来可以说“训练记录”：最近 14 天的每次训练和按类型的汇总。
```

## When something is missing

- X = T has no record yet. Do not show another day in its place.
  `Today's activity is not here yet. Open the Oura app, let it sync, then say "activity details" again.`
  `今天的活动数据还没到。打开 Oura app 等它同步完，再说一次“活动详情”。`
- An earlier X has no record: `The ring has no activity record for <Thu 3 Dec>.` / `戒指没有 <12月3日 周四> 的活动记录。`
- Fewer than 5 baseline days, or no records at all: as review-method.md says.

## Never

- Treat today so far as a full day, set it against a full day as behind or ahead, or put it in a median.
- Print or summarise the per-minute series that come with the detail record.
- Turn calories into anything else: no deficit, no food, no weight, no "burned off".
- Bring a target from outside the record: no 10,000 steps, no recommended minutes, no hours of sitting that are "too many". Oura's own goal is shown as it is.
- Say what sitting, resting or an inactivity alert means for health. They are durations and a count.
- Give a baseline, a trend or a comparison for a line that only the detail record carries.
