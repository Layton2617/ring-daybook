---
name: ring-sleep
description: One night of Oura Ring sleep in full (stages, time to fall asleep, heart rate, breathing rate, naps, score contributors), or the last N nights. Use for "sleep details", "deep sleep", "REM", "naps", "睡眠详情", "深睡", "小睡", "呼吸频率".
argument-hint: "[date | number of nights]"
---

# /ring-sleep

Asked for: `$ARGUMENTS`. If empty, take it from what the person said.

- Nothing, or "last night": **one night**, X = T.
- A date: **one night**, X = that date, read as the morning they woke up. "The night of 3 Dec" / “3 号晚上” began that evening, so X is the day after. The title says which night it is.
- A number of days: **the list**, N = that number, 90 at most.

Windows, baseline, arithmetic, formats, fixed sentences and demo mode are in `.claude/rules/review-method.md`; capabilities in `.claude/rules/data-source.md`.

## One night

- Sleep night detail for X: the night itself and its naps.
- Sleep score for X-14..X: the score and seven contributors of X, and the score's baseline.
- Sleep periods (range) for X-14..X: the baselines of total sleep, efficiency, HRV and lowest heart rate.

The night's own lines come from the detail record. If there is none but the range form has day X, use that and drop the lines only the detail carries. Stage percentages are of total sleep; awake time gets none. A late nap (data-source.md, Days) is marked `(the evening before)` / `（前一天傍晚）`. No naps: no Naps section, unless the person asked about naps (review-method.md, Replies).

```
**Sleep in detail · night ending <Mon 7 Dec>**
Ring estimates. Baseline: the median of the 14 nights before (lowest–highest). A line without one is this night only.

**The night** · baseline <23 Nov–6 Dec>, <n> nights
- Sleep score <v> · baseline <med> (<lo>–<hi>)
- Total sleep <v> · baseline <med> (<lo>–<hi>)
- Bedtime <hh:mm> → wake <hh:mm> · time in bed <v>
- Sleep efficiency <v>% · baseline <med>% (<lo>–<hi>)
- Sleep latency (time to fall asleep) <v>

**Stages**
- Deep sleep <v> (<p>% of total sleep)
- REM sleep <v> (<p>%)
- Light sleep <v> (<p>%)
- Awake <v>

**Heart and breathing**
- Average HRV <v> ms · baseline <med> (<lo>–<hi>)
- Lowest heart rate <v> bpm · baseline <med> (<lo>–<hi>)
- Average heart rate <v> bpm
- Breathing rate <v> /min

**Sleep score contributors** · each is Oura's 1–100 score for that part, not a measurement
deep sleep <v> · efficiency <v> · latency <v> · REM sleep <v> · restfulness <v> · timing <v> · total sleep <v>

**Naps** · the ones Oura counts with this day
- <hh:mm>–<hh:mm> · <v> asleep
Next: say "readiness details" for today's readiness score and its nine contributors.
```

```
**睡眠详情 · <12月7日 周一>早上结束的一晚**
戒指的估算值。个人基线（baseline）：此前 14 晚的中位数（最低–最高）。没有个人基线的行只是这一晚的数值。

**这一晚** · 个人基线 <11月23日–12月6日>，<n> 晚
- 睡眠分数（sleep score）<v> · 个人基线 <med>（<lo>–<hi>）
- 总睡眠 <v> · 个人基线 <med>（<lo>–<hi>）
- 上床 <hh:mm> → 起床 <hh:mm> · 卧床时间（time in bed）<v>
- 睡眠效率（sleep efficiency）<v>% · 个人基线 <med>%（<lo>–<hi>）
- 入睡时间（sleep latency）<v>

**睡眠阶段**
- 深睡（deep sleep）<v>（占总睡眠 <p>%）
- 快速眼动睡眠（REM sleep）<v>（<p>%）
- 浅睡（light sleep）<v>（<p>%）
- 清醒 <v>

**心率与呼吸**
- 平均心率变异性（HRV）<v> ms · 个人基线 <med>（<lo>–<hi>）
- 最低心率（lowest heart rate）<v> 次/分 · 个人基线 <med>（<lo>–<hi>）
- 平均心率 <v> 次/分
- 呼吸频率（breathing rate）<v> 次/分

**睡眠分数的贡献因子（contributor）** · 每一项是 Oura 给这一部分打的 1–100 分，不是测量值
深睡 <v> · 睡眠效率 <v> · 入睡时间 <v> · 快速眼动睡眠 <v> · 安稳度 <v> · 作息时间 <v> · 总睡眠 <v>

**小睡** · Oura 算在这一天里的
- <hh:mm>–<hh:mm> · 睡着 <v>
接下来可以说“准备度详情”：今天的准备度分数和它的九个贡献因子。
```

## The list

Sleep score and Sleep periods (range) for the last N nights (L = T), newest first. More than 14 rows: 7-day rows as review-method.md, Replies, says, with bedtime as earliest–latest.

```
**Sleep · last <N> nights** · <24 Nov–7 Dec>
Ring estimates. Each row is the night that ended that morning; `—` means no record.

| Night ending | Sleep score | Total sleep | Bedtime → wake | Sleep efficiency |
|---|---|---|---|---|
| <Mon 7 Dec> | <v> | <v> | <hh:mm> → <hh:mm> | <v>% |

These <N> nights: sleep score <med> (<lo>–<hi>, n=<n>) · total sleep <med> (<lo>–<hi>) · sleep efficiency <med>% (<lo>–<hi>)
Newest night beside its baseline (<23 Nov–6 Dec>, <n> nights): sleep score <v> · baseline <med> (<lo>–<hi>); total sleep <v> · baseline <med> (<lo>–<hi>)
Next: say "compare weekdays and weekends" for weekday nights beside weekend nights.
```

```
**睡眠 · 最近 <N> 晚** · <11月24日–12月7日>
戒指的估算值。每一行是当天早上结束的那一晚；`—` 表示没有记录。

| 起床日 | 睡眠分数（sleep score） | 总睡眠 | 上床 → 起床 | 睡眠效率（sleep efficiency） |
|---|---|---|---|---|
| <12月7日 周一> | <v> | <v> | <hh:mm> → <hh:mm> | <v>% |

这 <N> 晚：睡眠分数 <med>（<lo>–<hi>，n=<n>）· 总睡眠 <med>（<lo>–<hi>）· 睡眠效率 <med>%（<lo>–<hi>）
最新一晚和它的个人基线（baseline，<11月23日–12月6日>，<n> 晚）：睡眠分数 <v> · 个人基线 <med>（<lo>–<hi>）；总睡眠 <v> · 个人基线 <med>（<lo>–<hi>）
接下来可以说“对比工作日和周末”：工作日的夜晚和周末的夜晚并排看。
```

## When something is missing

- X = T has no record but earlier nights do: only the "last night is not here yet" sentence, with `sleep details` / `睡眠详情`. In the list that night is a `—` row.
- An earlier X has no record: `The ring has no night on record for <Thu 3 Dec>.` / `戒指没有 <12月3日 周四> 这一晚的记录。`
- Fewer than 5 baseline nights, a new ring, or no records at all: as review-method.md says.
- The person notices a heart-rate figure differs from the Oura app: data-source.md, Days, explains it.

## Never

- Print, summarise or compute from the series and phase strings that come with the detail record.
- Judge a stage, the latency, the breathing rate or a heart number: no "enough deep sleep", "low REM", "normal", "good", no typical amounts or percentages for other people, no ideal hours.
- Name a sleep disorder or any condition, or offer a cause for a short, broken or restless night.
- Give a baseline, a trend or a comparison for a line that only the detail record carries.
- Confirm or deny that a one-night number went up or down, or fetch another night to check: `This tool reads <breathing rate> one night at a time, so it cannot show whether it changed.` / `<呼吸频率>只能一晚一晚地读，所以看不出它有没有变化。`
- Advise on how to get more of a stage or change a number (habits, supplements, devices). This item reports.
- Asked what a number means for their health: the number, its baseline where it has one, and the fixed sentence in CLAUDE.md.
