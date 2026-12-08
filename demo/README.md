# Demo data

Made up. Nobody's data. Read only in demo mode; nothing here is ever changed.

- `D-0` is today, `D-1` yesterday, and so on back to `D-90`. Turn an offset into a date with today's date before showing it.
- `—` is no record or no value: unknown, never zero.
- Each table stands in for what the capability of the same name returns, already in display units. The day rules are the real ones: a night, its readiness and its blood oxygen sit under the day it ended; an activity row is that day, and `D-0 (so far)` is partial.
- Every data type counts as turned on, tags and sessions included.
- Notes, the goal, the weekly focus, tag names, tag text and workout labels are written `English · 中文`: show and match only the half in the reply language, as if it were the whole text.

| Capability | Where |
|---|---|
| Sleep score (the score), Sleep periods, Blood oxygen | `sample-days.md`, Nights |
| Readiness | `sample-days.md`, Readiness |
| Activity | `sample-days.md`, Activity |
| Sleep score contributors, Sleep night detail, naps | `sample-details.md` |
| Activity day detail | `sample-details.md` |
| Workouts, Tags, Sessions | `sample-logged.md` |
| Any of the first three rows before D-20 | `sample-history.md`, D-90 to D-21: scores and range values only |

Contributors, the two detail tables and sessions exist for D-20 to D-0 only; before that they are unknown. Nothing exists before D-90. Open only the files the item needs.

## The demo person

In place of `notes/profile.md`:

```
- reply language: (the language the person writes in)
- call me: (no name)
- goal: go to bed at a more regular time · 上床时间更规律
- usual bedtime: 23:30
- usual wake time: 07:00
- keep in mind: (nothing)
- weekly focus: lights out by 23:30 · 23:30 前关灯
- since: D-20
```

In place of `notes/notes.md`:

```
- D-20 note: late dinner out · 晚饭吃得晚，在外面吃的
- D-19 note: late dinner again, home late · 又是晚饭吃得晚，回家也晚
- D-16 note: 10 km run · 跑了 10 公里
- D-13 note: late dinner out · 晚饭吃得晚，在外面吃的
- D-12 note: late dinner again, home late · 又是晚饭吃得晚，回家也晚
- D-10 note: ring left on the charger overnight · 戒指放在充电座上一整晚
- D-8 note: 10 km run · 跑了 10 公里
- D-7 weekly focus: lights out by 23:30 · 23:30 前关灯
- D-6 note: late dinner out · 晚饭吃得晚，在外面吃的
- D-5 note: late dinner again, home late · 又是晚饭吃得晚，回家也晚
- D-4 note: evening flight, work trip · 晚上的航班，出差
- D-3 note: trip: on foot all day · 出差：走了一整天
- D-2 note: flight home · 坐飞机回家
```
