---
name: ring-sessions
description: Oura meditation and breathing sessions of the last 7 days (length, mood, heart rate, HRV). An optional extra, off until turned on. Use for "meditation sessions", "breathing sessions", "my sessions", "冥想与呼吸", "冥想记录", "呼吸练习".
argument-hint: "[week ending date]"
---

# /ring-sessions

Asked for: `$ARGUMENTS`. If empty, take it from what the person said.

- Nothing: the 7 days T-6..T.
- "The week before", or a date: the 7 days ending there.
- More than 7 days: show the newest 7 and offer the 7 before. Never more than 7 days in one reply.

Windows, arithmetic, formats, fixed sentences and demo mode are in `.claude/rules/review-method.md`; capabilities in `.claude/rules/data-source.md`.

## Is it turned on?

In demo mode it is: skip this. Otherwise call Connection and read the granted data types as data-source.md, Status and scopes, says.

- Sessions granted: go on.
- Not granted, or the Sessions call is refused with HTTP 403: the "not turned on" sentence from review-method.md, and stop. Never "you have no sessions". If they say yes, give the four steps of the enable path from data-source.md, each command in its own copy block exactly as written there. If the request already asks how to turn it on, give the sentence without its last question and go straight to the four steps.
- Granted data types unknown: go on. If Sessions then comes back empty, say that it cannot tell whether sessions are turned off or there are none, and offer the steps.

## Fetch

Sessions for the 7 days; a large result is halved as data-source.md says. No baseline: sessions are shown as they are.

- Length = end minus start. Rows newest first.
- Session type: breathing 呼吸练习, meditation 冥想, relaxation 放松, nap 小睡, rest 休息; any other type as written.
- Mood is the person's own rating in the Oura app, repeated as rated: bad 差, worse 更差, same 一样, good 好, great 很好; none given is `—`.
- Heart rate and HRV: from each series only the lowest and the highest of the values that exist, plus the median when the series has 30 values or fewer (a hand-sorted median of a longer one is not reliable). No series: `—`.

```
**Meditation and breathing · <1–7 Dec>**
Sessions you started in the Oura app. Heart rate and HRV are the ring's estimates during the session: lowest–highest.

| Day | Session | Start · length | Mood | Heart rate | HRV |
|---|---|---|---|---|---|
| <Sat 5 Dec> | <meditation> | <21:40> · <12 min> | <good> | <54–66 bpm, median 58> | <38–61 ms, median 47> |

<n> sessions · <1h 05m> in all
Next: say "sleeping heart rate" for your heart rate and HRV during sleep, night by night.
```

```
**冥想与呼吸练习（session）· <12月1日–7日>**
你在 Oura app 里开始的练习。心率和心率变异性（HRV）是戒指在练习期间的估算值：最低–最高。

| 日期 | 练习 | 开始 · 时长 | 心情 | 心率 | 心率变异性 |
|---|---|---|---|---|---|
| <12月5日 周六> | <冥想> | <21:40> · <12 分钟> | <好> | <54–66 次/分，中位数 58> | <38–61 ms，中位数 47> |

共 <n> 次 · 合计 <1 小时 5 分>
接下来可以说“睡眠心率”：每晚睡眠期间的心率和心率变异性。
```

## When something is missing

- Turned on, and no sessions in the 7 days:
  `Nothing recorded for sessions in these 7 days. Sessions are the meditation, breathing, relaxation, nap and rest sessions started in the Oura app; none started means none listed.`
  `这 7 天里没有冥想与呼吸练习的记录。这里列的是在 Oura app 里开始的冥想、呼吸、放松、小睡和休息练习；没有开始过，就不会有记录。`
  Then the Next line.

## Never

- Print a series, or give more of it than lowest, median and highest.
- Say what a session did: no "it calmed you", "it worked", "your HRV improved", "it helped you sleep". Numbers side by side only, never a cause.
- Put an adjective on a heart rate or HRV value, compare it with a range for other people, or set it against the sleep baseline as lower or higher than it "should" be.
- Read a state of mind from mood, type, how often they practise, or the numbers: no "stressed", "anxious", "calmer". Mood is repeated as they rated it.
- Recommend a practice as a remedy for anything.
- Asked what a value means for their health: the fixed sentence in CLAUDE.md.
