# Review method

Shared by every `ring-*` skill and by any question outside them. Capability and command names are the ones in `data-source.md`; argument shapes, fields, day rules, limits and Failures are defined there and not repeated here. CLAUDE.md (language, boundaries, notes) applies to everything. Where a skill is silent, this file decides.

## Live or demo

- Demo mode starts with the demo item and lasts until the person says connect or stop ("stop the demo"), or the session ends. While it is on: no ring call and no Check, except by the check connection item, which tests the real setup; the files in `demo/` stand in for the records, the profile and the notes, by day offset (`D-0` is today, `D-1` yesterday); every data type counts as granted; every reply starts with `Demo · made-up data, not yours.` (the two red-flag messages in CLAUDE.md stand alone, without it); nothing is written to `notes/`. Every menu item otherwise runs exactly as written. Connect ends demo mode; check connection and "my data and privacy" always describe the real setup.
- Otherwise live. Before an item that reads ring data:
  1. No `notes/profile.md`: give the first-contact choices from CLAUDE.md and stop.
  2. Read `notes/profile.md` and `notes/notes.md` (it may not exist yet).
  3. Make the item's calls together. If one fails, find it in Failures, say in one or two sentences what is wrong and how to fix it, and stop.

## Days and windows

T = today, from the Today's date command (demo mode too); T-1 is yesterday. A date the person gives ("on 3 Dec", "last Tuesday", "the day before yesterday") is worked out from T and said back as a date.

| Capability | Newest full day, L |
|---|---|
| Readiness, Sleep score, Sleep periods, Blood oxygen | T: the night that ended this morning |
| Activity | T-1. Day T is partial: shown only as "today so far", never in a median |
| Workouts, Tags, Sessions | T, as far as logged |

- One day X beside its baseline: fetch X-14..X. The value is the record with day = X; the baseline days are X-14..X-1. "Last night" and "today" are X = T; "yesterday's activity" is X = T-1.
- A list of the last N days: L-N+1..L (N is the skill's default unless the person gives one). Fetch from L-14 when N is under 15, so the newest row has its baseline.
- Two periods against each other (week, month, trend, compare): whole days ending T-1 for every capability, so both sides cover the same dates. The last N days are T-N..T-1; the N before are T-2N..T-N-1. Weeks inside a longer window are 7-day blocks counted back from T-1.
- A note or tag on day X sits beside that day's activity and the next morning's (X+1) sleep and readiness; a period review fetches day T as well for that.
- Longer than one call allows: consecutive calls, as data-source.md says. More than its call budget: do the newest part and offer the rest as a follow-up.

## Baseline

- Baseline of a metric = its values that exist on the baseline days: median, lowest, highest, and n = how many. Written `baseline <med> (<lo>–<hi>)`. The date range and n go once in the section heading; a metric whose n differs carries its own: `(<lo>–<hi>, <n> nights)`. Counts read nights for sleep-time values, days elsewhere.
- n below 5: write `baseline not ready (<n> days)` in its place and just report the value.
- In a list only the newest row carries a baseline. Under the table give the median, lowest–highest and n of the listed days.
- Fields that only the two detail capabilities carry (stage durations, sleep latency, time in bed, breathing rate, average sleeping heart rate; activity contributors, time split, inactivity alerts, targets) are one value for the night or day shown: no baseline, no trend, no comparison.

## Moved or held

For two sets of days, A the newer and B the older: median and n of each. If either n is below 4: `not compared` in a table cell, `not enough to compare` in a sentence. Otherwise A median minus B median:

- `moved +<x>` / `moved −<x>` when the difference is at least 5 points for a score, 3 points of sleep efficiency, 20 minutes of total sleep, 5 ms of HRV, 3 bpm of lowest heart rate or 1,000 steps; otherwise `held`.
- These sizes only keep day-to-day noise out. Never state them, and never treat them as healthy or unhealthy.
- A metric with no size here (blood oxygen, temperature deviation, calories, distance, workout time, bedtime, anything else): both medians with n, and no word.
- Direction of a trend is this same comparison between the window's newest 7 days and its oldest 7 days.
- Things are set side by side. Never say or imply that one caused the other.

## Arithmetic and wording

- Median = sort the values and take the middle one, or the mean of the middle two. Work it out value by value; do not estimate and do not run code for it, since any other command asks the person for permission.
- Round to a whole number, halves up, and take differences between the rounded medians so the numbers shown add up; durations to the minute; blood oxygen, breathing rate and temperature deviation to one decimal.
- A missing day, a missing field or a null is unknown, never zero: its line is dropped (in a table `—`), it stays out of medians, and n says how many days were counted.
- Ring values are estimates: one line under the title says so, and in a sentence it is "the ring estimates 6h 40m".
- Clock times as the record writes them (that is the person's local time), 24-hour `23:40`; never convert. In a bedtime range, times after midnight count as later than times before it.
- Durations `6h 52m`, under an hour `24 min`. Dates `Mon 7 Dec`, ranges `23 Nov–6 Dec`. Steps with a thousands separator. Distance in km with one decimal (`5.2 km`). `kcal`, `bpm`, `ms`, breathing rate `14.5 /min`, blood oxygen `96.8%`, temperature deviation signed (`+0.2 °C`).
- Contributor names in plain words. A contributor is a 1–100 score, not the measurement: `resting heart rate 78`, never `78 bpm`.
  - Readiness: activity balance, body temperature, HRV balance, previous day activity, previous night, recovery index, resting heart rate, sleep balance, sleep regularity.
  - Sleep score: deep sleep, efficiency, latency, REM sleep, restfulness, timing, total sleep.
  - Activity: meet daily targets, move every hour, recovery time, stay active, training frequency, training volume.
- Other fixed words: total sleep, awake, nap, bedtime, wake, steps, active calories, average heart rate.

## Replies

- A skill's outline is fixed: same headings, same order. A missing field drops its line; nothing is added between sections.
- A question about one part of an item (steps today, sitting time, breathing rate, deep sleep and REM, naps, temperature deviation, one contributor) gets the title, the estimates line, only the section that holds it, and the next-step line; the calls stay the same. If that part is not in the record, say so in one line, e.g. `No naps on record for <Sun 6 Dec>.`
- One screen. Lists are tables of at most about 14 rows; a longer range is shown as 7-day medians plus its highest and lowest day. No JSON, tool names or field names.
- The last line is at most one next step: the phrase to say for one other menu item, taken from `ring-menu`. `Next: say "<phrase>" for <what it shows>.` Leave it out when the reply already ends with a question to the person or a setup step, and after the fixed messages in CLAUDE.md, Boundaries. Never suggest an optional extra that is not turned on.

## Fixed sentences

Used as written, with `<...>` filled in.

- No record for last night, but earlier nights exist. Never show an earlier night as last night.
  `Last night is not here yet: the ring was not worn, or the phone app has not synced. Open the Oura app, let it sync, then say "<this item's phrase>" again.`
- New ring (Activity has records; sleep and readiness have none in the whole window). Normal, not a failure.
  `The ring has no night on record yet. Wear it tonight, open the Oura app tomorrow morning, then say "good morning".`
- No records of any kind: run the check connection item.
- Nothing in the window: `Nothing recorded for <workouts> in these <N> days.` For Blood oxygen, Tags and Sessions add the reasons from their Failures rows.
- Tags or Sessions not granted. Then, if they say yes, the enable path from data-source.md.
  `<Tags / Sessions> are not turned on. They are an optional extra and may not be available for your Oura application. Want the steps to turn them on?`
- One of the five default data types not granted.
  `Your connection does not include <blood oxygen>. Renewing it with every box ticked fixes that: say "check connection".`
- Not supported (the list is in data-source.md). Never estimate it from other numbers.
  `This tool cannot read <stress>. If your Oura app shows it, that is the place to look.`
- Daytime heart rate.
  `This tool cannot read daytime heart rate. It can show your heart rate and HRV during sleep: say "sleeping heart rate".`
