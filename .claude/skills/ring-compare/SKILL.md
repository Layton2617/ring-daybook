---
name: ring-compare
description: Sets two groups of days side by side as medians. Two periods, weekdays and weekends, before and after a date, or days with and without a note or tag. Use for "compare weekdays and weekends", "compare", "对比工作日和周末", "对比".
argument-hint: "[weekdays and weekends | PERIOD and PERIOD | before and after DATE | days with NOTE]"
---

# /ring-compare

Request: `$ARGUMENTS` (or what the person said). Nothing given: weekdays and weekends.

Windows, moved or held, arithmetic, formats, fixed sentences and demo mode are in `.claude/rules/review-method.md`; capabilities in `.claude/rules/data-source.md`.

| Form | Side A | Side B | Window |
|---|---|---|---|
| Two periods ("November and October", "the last 14 days and the 14 before") | the newer period | the older period | as given, at most 31 days a side |
| Before and after a date D | D..D+13 | D-14..D-1 | 14 days a side, or the number they give up to 30 |
| Weekdays and weekends | Saturdays and Sundays | Mondays to Fridays | the last 28 days, or the number they give up to 60 |
| Days with a note or tag | the days that have it | every other day of the window | the last 28 days, or the number they give up to 60 |

- Every side ends at T-1 at the latest: a period that reaches today is cut there. Periods are said back as dates in the title. A longer request: the newest part that fits, and say so.
- Sleep and readiness belong to the morning they are dated: a weekend night is one that ended on a Saturday or Sunday. For a note or tag on day X, activity is day X and sleep and readiness are the next morning (X+1); every side-B day is paired the same way, so fetch through T.
- Note: the `note` lines in `notes/notes.md` whose text contains the words given, case ignored. Tag: first Connection; `tag` not granted means the not-turned-on sentence and stop; otherwise Tags over the window, matching the text or tag as written. Neither named: ask `Which note or tag? For example "compare days with late dinner".` / `哪条备注或标签？比如“对比有‘晚饭吃得晚’的日子”。` and stop.
- A date or period is named by its dates only. A reason the person gives that Notes would not store (an illness, a medication, a supplement) is not repeated and not written down.
- Rows: the eight below. If the person names metrics, only those; also available are bedtime, temperature deviation, active calories, distance (Sleep periods, Readiness, Activity) and blood oxygen (Blood oxygen).
- Fetch Sleep score, Sleep periods, Readiness and Activity over both sides, only the capabilities the rows need: at most 8 calls, plus Connection and Tags for a tag.
- Each row: median and n of each side. Last cell: Moved or held, A against B. For two periods and for before and after the words are `moved` / `held`. For weekdays and weekends and for days with and without, where nothing moved in time, they are `differs +<x>` / `differs −<x>` / `about the same` (`相差 +<x>` / `相差 −<x>` / `相近`). A metric with no size: both medians, no word.

Reply in exactly this shape. The third line is only for the two forms it names.

```
**Compare · <weekends> against <weekdays> · <9 Nov–6 Dec>**
Ring estimates as medians; n = days with data. The numbers sit side by side; nothing here shows that one thing caused another.
<Weekend nights are those that ended on a Saturday or Sunday. | Days with "<late dinner>": <18 Nov, 25 Nov, 2 Dec, 5 Dec>; sleep and readiness are the next morning's.>

| | <Weekends> | <Weekdays> | |
|---|---|---|---|
| Sleep score | <med> (n=<n>) | <med> (n=<n>) | <differs ±x / about the same / not compared> |
| Total sleep | | | |
| Sleep efficiency | | | |
| Average HRV | | | |
| Lowest heart rate | | | |
| Readiness | | | |
| Activity score | | | |
| Steps | | | |

Next: say "monthly review" for the last 30 days against the 30 before.
```

```
**对比 · <周末>对比<工作日> · <11月9日–12月6日>**
戒指的估算值，取中位数；n 为有数据的天数。数字只是并排放在一起，说明不了谁导致了谁。
<周末的夜晚指在周六或周日早上结束的那一晚。 | 有“<晚饭吃得晚>”的日子：<11月18日、25日，12月2日、5日>；睡眠和准备度取第二天早上的。>

| | <周末> | <工作日> | |
|---|---|---|---|
| 睡眠分数（sleep score） | <med>（n=<n>） | <med>（n=<n>） | <相差 ±x / 相近 / 不比较> |
| 总睡眠 | | | |
| 睡眠效率（sleep efficiency） | | | |
| 平均心率变异性（HRV） | | | |
| 最低心率（lowest heart rate） | | | |
| 准备度（readiness） | | | |
| 活动分数（activity score） | | | |
| 步数 | | | |

接下来可以说“月回顾”：最近 30 天对比再往前 30 天。
```

- A side with fewer than 4 days in all: no table. `Not enough to compare: <days with "late dinner"> has <2> days, and each side needs at least 4.` / `天数不够，不比较：<有“晚饭吃得晚”的日子>只有 <2> 天，每一边至少要 4 天。`
- A side with fewer than 4 values for one metric: `not compared` in that row.
- No note or tag matches: `No note or tag contains "<words>" in these <28> days.` / `这 <28> 天里没有包含“<words>”的备注或标签。` Tags granted but empty: add the reason from the Tags Failures row.
- New ring, or no records on either side: the new-ring sentence or the "nothing in the window" sentence.
- Asked whether one thing causes the other ("does a late dinner hurt my sleep"): the table, then `These days sit side by side. The ring data cannot show that one caused the other.` / `这些数字只是并排放在一起。戒指数据说明不了是不是其中一个导致了另一个。`
- Demo mode: the same on the demo files; their notes and tags count.
- Never: because, due to, leads to, affects, helps, hurts, thanks to, or any other cause word; better or worse; advice drawn from a difference ("so avoid late dinners"); the sizes used.
