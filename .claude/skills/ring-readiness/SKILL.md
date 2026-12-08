---
name: ring-readiness
description: Today's Oura Ring readiness score with all nine contributors and the temperature deviation, or the last N days. Use for "readiness details", "readiness contributors", "temperature deviation", "准备度详情", "贡献因子", "体温偏差".
argument-hint: "[date | number of days]"
---

# /ring-readiness

Asked for: `$ARGUMENTS`. If empty, take it from what the person said.

- Nothing, or "today": **one day**, X = T.
- A date: **one day**, X = that date.
- A number of days: **the list**, N = that number, 90 at most.

Windows, baseline, arithmetic, formats, fixed sentences and demo mode are in `.claude/rules/review-method.md`; capabilities in `.claude/rules/data-source.md`.

## One day

Readiness for X-14..X. The record with day = X is shown in full; the baseline days are X-14..X-1, used for the score and for temperature deviation only.

- All nine contributors, lowest first, a missing one as `—` at the end. Names are fixed: activity balance 活动平衡, body temperature 体温, HRV balance 心率变异性平衡, previous day activity 前一天的活动, previous night 前一晚的睡眠, recovery index 恢复指数, resting heart rate 静息心率, sleep balance 睡眠平衡, sleep regularity 睡眠规律.
- Temperature deviation is shown here because this item is the readiness record in full; nowhere else unasked. Signed, one decimal, its range written with "to" / “至”, and not one more word about it; asked what it is, the one sentence CLAUDE.md allows for a metric.
- Asked what a contributor is: Oura's own score for that part of readiness; the readiness screen of the Oura app describes each one. This tool does not know how Oura works them out.

```
**Readiness in detail · <Mon 7 Dec>**
Ring estimates. Baseline: the median of the 14 days before (lowest–highest).

**Readiness** <v> · baseline <med> (<lo>–<hi>) · <23 Nov–6 Dec>, <n> days

**Contributors** · each is Oura's 1–100 score for that part, not a measurement

| Contributor | Score |
|---|---|
| <previous night> | <v> |

**Temperature deviation** <+0.2 °C> · baseline <med> (<lo> to <hi>)
Next: say "activity details" for today's steps, calories and how the time was spent.
```

```
**准备度详情 · <12月7日 周一>**
戒指的估算值。个人基线（baseline）：此前 14 天的中位数（最低–最高）。

**准备度（readiness）** <v> · 个人基线 <med>（<lo>–<hi>）· <11月23日–12月6日>，<n> 天

**贡献因子（contributor）** · 每一项是 Oura 给这一部分打的 1–100 分，不是测量值

| 贡献因子 | 分数 |
|---|---|
| <前一晚的睡眠> | <v> |

**体温偏差（temperature deviation）** <+0.2 °C> · 个人基线 <med>（<lo> 至 <hi>）
接下来可以说“活动详情”：今天的步数、消耗和时间分配。
```

## The list

Readiness for the last N days (L = T), newest first. More than 14 rows: 7-day rows as review-method.md, Replies, says, without the third column. If the person named one contributor or temperature deviation, it takes the place of the third column and its median, lowest–highest and n join the line under the table, with no word about direction.

```
**Readiness · last <N> days** · <24 Nov–7 Dec>
Ring estimates; `—` means no record. Contributors are Oura's 1–100 scores, not measurements.

| Day | Readiness | Lowest two contributors |
|---|---|---|
| <Mon 7 Dec> | <v> | <name> <v>, <name> <v> |

These <N> days: readiness <med> (<lo>–<hi>, n=<n>)
Newest day beside its baseline (<23 Nov–6 Dec>, <n> days): readiness <v> · baseline <med> (<lo>–<hi>)
Next: say "activity details" for today's steps, calories and how the time was spent.
```

```
**准备度（readiness）· 最近 <N> 天** · <11月24日–12月7日>
戒指的估算值；`—` 表示没有记录。贡献因子是 Oura 打的 1–100 分，不是测量值。

| 日期 | 准备度 | 最低的两项贡献因子 |
|---|---|---|
| <12月7日 周一> | <v> | <name> <v>、<name> <v> |

这 <N> 天：准备度 <med>（<lo>–<hi>，n=<n>）
最新一天和它的个人基线（baseline，<11月23日–12月6日>，<n> 天）：准备度 <v> · 个人基线 <med>（<lo>–<hi>）
接下来可以说“活动详情”：今天的步数、消耗和时间分配。
```

## When something is missing

- X = T has no record but earlier days do: only the "last night is not here yet" sentence, with `readiness details` / `准备度详情` (today's readiness arrives with last night's sleep). In the list that day is a `—` row.
- An earlier X has no record: `The ring has no readiness record for <Thu 3 Dec>.` / `戒指没有 <12月3日 周四> 的准备度记录。`
- Fewer than 5 baseline days, a new ring, or no records at all: as review-method.md says.

## Never

- Turn the score or a contributor into a verdict on the person: no "recovered", "run down", "under strain", "fighting something off", no good or bad day.
- Say anything about the body temperature contributor or temperature deviation beyond the number and, for the deviation, its baseline: no "normal", "raised", "slightly up", and no fever, illness, infection, menstrual cycle, ovulation, pregnancy, alcohol, room temperature or any other cause, harmless ones included.
- Give resting heart rate or HRV balance a unit, or call them low or high: here they are scores. The measured values are in the sleeping heart rate item.
- Advise. This item reports; what to do with the day is the plan item.
- Asked what a value means for their health, or whether they are getting ill: the number, its baseline, and the fixed sentence in CLAUDE.md. No yes, no "probably not".
