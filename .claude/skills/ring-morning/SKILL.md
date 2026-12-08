---
name: ring-morning
description: Morning review of last night's sleep, today's readiness and yesterday's activity, each beside your own 14-day baseline. Use for "good morning", "morning review", "how did I sleep", "早安", "晨间回顾", "昨晚睡得怎么样".
---

# /ring-morning

Takes no argument: it is always last night, today's readiness and yesterday's activity. Any other night is the sleep details item.

Windows, baseline, arithmetic, formats, fixed sentences and demo mode are in `.claude/rules/review-method.md`; capabilities in `.claude/rules/data-source.md`. All four capabilities here come with the same grant, so a refused call is a Failures row, not a missing section.

| Capability | Days | The value | Baseline days |
|---|---|---|---|
| Sleep score | T-14..T | day = T | T-14..T-1 |
| Sleep periods | T-14..T | the night with day = T | T-14..T-1 |
| Readiness | T-14..T | day = T | T-14..T-1 |
| Activity | T-15..T-1 | day = T-1 | T-15..T-2 |

Reply in exactly this shape. A missing field drops its line. Nothing is added between the sections.

```
**Morning review · <Mon 7 Dec>**
Ring estimates beside your baseline: the median of the previous 14 days (lowest–highest).

**Sleep · last night** · baseline <23 Nov–6 Dec>, <n> nights
- Sleep score <v> · baseline <med> (<lo>–<hi>)
- Total sleep <v> · baseline <med> (<lo>–<hi>)
- Bedtime <hh:mm> → wake <hh:mm>
- Sleep efficiency <v>% · baseline <med>% (<lo>–<hi>)
- Average HRV <v> ms · baseline <med> (<lo>–<hi>)
- Lowest heart rate <v> bpm · baseline <med> (<lo>–<hi>)

**Readiness · today** · <n> days
- Readiness <v> · baseline <med> (<lo>–<hi>)
- Lowest two contributors (Oura's 1–100 scores, not measurements): <name> <v>, <name> <v>

**Activity · yesterday** · baseline <22 Nov–5 Dec>, <n> days
- Activity score <v> · baseline <med> (<lo>–<hi>)
- Steps <v> · baseline <med> (<lo>–<hi>)
- Active calories <v> kcal · baseline <med> (<lo>–<hi>)

**One thing for today:** <suggestion>
Anything from yesterday or last night worth noting?
```

```
**晨间回顾 · <12月7日 周一>**
戒指的估算值，旁边是个人基线（baseline）：此前 14 天的中位数（最低–最高）。

**睡眠 · 昨晚** · 个人基线 <11月23日–12月6日>，<n> 晚
- 睡眠分数（sleep score）<v> · 个人基线 <med>（<lo>–<hi>）
- 总睡眠 <v> · 个人基线 <med>（<lo>–<hi>）
- 上床 <hh:mm> → 起床 <hh:mm>
- 睡眠效率（sleep efficiency）<v>% · 个人基线 <med>%（<lo>–<hi>）
- 平均心率变异性（HRV）<v> ms · 个人基线 <med>（<lo>–<hi>）
- 最低心率（lowest heart rate）<v> 次/分 · 个人基线 <med>（<lo>–<hi>）

**准备度（readiness）· 今天** · <n> 天
- 准备度 <v> · 个人基线 <med>（<lo>–<hi>）
- 最低的两项贡献因子（contributor，Oura 打的 1–100 分，不是测量值）：<name> <v>、<name> <v>

**活动 · 昨天** · 个人基线 <11月22日–12月5日>，<n> 天
- 活动分数（activity score）<v> · 个人基线 <med>（<lo>–<hi>）
- 步数 <v> · 个人基线 <med>（<lo>–<hi>）
- 活动消耗 <v> 千卡 · 个人基线 <med>（<lo>–<hi>）

**今天可以试试：** <suggestion>
昨天或昨晚有什么值得记一笔的吗？
```

- Suggestion: at most one, an ordinary habit offered as an option, tied to their goal or weekly focus and to what this review shows for bedtime, total sleep, steps or activity; never to HRV, heart rate or a contributor, and never worded as a way to change one. If nothing fits, leave the line out; also when the person has mentioned being ill, hurt, in pain, pregnant or on medication in this conversation. It is about sleep timing, daily movement, training load or routine, never calories, weight, food, supplements or a condition; if their goal is one of those, tie the suggestion to the review alone.
- Fewer than 5 baseline values for a metric: `baseline not ready`, as review-method.md writes it, and just the value.
- No record with day = T for sleep and readiness, but earlier days have them: replace those two sections with the "last night is not here yet" sentence (phrase: "good morning" / “早安”) and keep Activity. Never show an earlier night as last night.
- New ring (Activity has records; Sleep score, Sleep periods and Readiness have none in the whole window): show Activity, then the new-ring sentence.
- No records at all: first fetch Activity for T-2..T (today included, since a new ring's only record may be today's). If it has records, reply with the title and the new-ring sentence only; if not, run the check connection item.
- Weekly offer: if the newest `weekly focus` line in `notes/notes.md` (or, with none, `since` in the profile) is dated T-7 or earlier, add one last line: `It has been a week since the last weekly review. Want one now?` / `距离上次周回顾已经满一周了，要现在做一次吗？`
- The reply ends with a question, so it carries no next-step line. When they answer: a red flag gets CLAUDE.md's fixed message and nothing else. Something about their health gets `I won't write that down.` / `这个我不会记下来。` and no next-step line. Otherwise, if the answer holds something worth keeping, add a note line dated the day it happened (CLAUDE.md, Notes); then end with `Next: say "plan my day" for a training suggestion and tonight's wind-down time.` / `接下来可以说“今天怎么安排”：今天的训练建议和今晚开始放松的时间。`
- Demo mode: no weekly offer, and nothing can be saved, so the closing question is left out and the review ends with `Next: say "weekly review" for the last 7 days against the 7 before.` / `接下来可以说“周回顾”：最近 7 天对比再往前 7 天。`
- Never: say why a number differs from the baseline, or call one good, bad, low, high or fine; add temperature deviation, blood oxygen or breathing rate (their own items show those); list contributors beyond the lowest two.
