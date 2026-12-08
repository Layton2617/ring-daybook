# Demo data

Made up. Nobody's data. Read only in demo mode; nothing here is ever changed.

- `D-0` is today, `D-1` yesterday, and so on back to `D-90`. Turn an offset into a date with today's date before showing it.
- `—` is no record or no value: unknown, never zero.
- Each table stands in for what the capability of the same name returns, already in display units. The day rules are the real ones: a night, its readiness and its blood oxygen sit under the day it ended; an activity row is that day, and `D-0 (so far)` is partial.
- Every data type counts as turned on, tags and sessions included.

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
- goal: go to bed at a more regular time
- usual bedtime: 23:30
- usual wake time: 07:00
- keep in mind: (nothing)
- weekly focus: lights out by 23:30
- since: D-20
```

In place of `notes/notes.md`:

```
- D-20 note: late dinner out
- D-19 note: late dinner again, home late
- D-16 note: 10 km run
- D-13 note: late dinner out
- D-12 note: late dinner again, home late
- D-10 note: ring left on the charger overnight
- D-8 note: 10 km run
- D-7 weekly focus: lights out by 23:30
- D-6 note: late dinner out
- D-5 note: late dinner again, home late
- D-4 note: evening flight, work trip
- D-3 note: trip: on foot all day
- D-2 note: flight home
```
