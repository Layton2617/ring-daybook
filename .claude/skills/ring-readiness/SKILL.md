---
name: ring-readiness
description: Today's Oura Ring readiness score with all nine contributors and the temperature deviation, or the last N days. Use for "readiness details", "readiness contributors", "temperature deviation".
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

- All nine contributors, lowest first, a missing one as `—` at the end. Names are fixed: activity balance, body temperature, HRV balance, previous day activity, previous night, recovery index, resting heart rate, sleep balance, sleep regularity.
- Temperature deviation is shown here because this item is the readiness record in full; nowhere else unasked. Signed, one decimal, its range written with "to", and not one more word about it; asked what it is, the one sentence CLAUDE.md allows for a metric.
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

## When something is missing

- X = T has no record but earlier days do: only the "last night is not here yet" sentence, with `readiness details` (today's readiness arrives with last night's sleep). In the list that day is a `—` row.
- An earlier X has no record: `The ring has no readiness record for <Thu 3 Dec>.`
- Fewer than 5 baseline days, a new ring, or no records at all: as review-method.md says.

## Never

- Turn the score or a contributor into a verdict on the person: no "recovered", "run down", "under strain", "fighting something off", no good or bad day.
- Say anything about the body temperature contributor or temperature deviation beyond the number and, for the deviation, its baseline: no "normal", "raised", "slightly up", and no fever, illness, infection, menstrual cycle, ovulation, pregnancy, alcohol, room temperature or any other cause, harmless ones included.
- Give resting heart rate or HRV balance a unit, or call them low or high: here they are scores. The measured values are in the sleeping heart rate item.
- Advise. This item reports; what to do with the day is the plan item.
- Asked what a value means for their health, or whether they are getting ill: the number, its baseline, and the fixed sentence in CLAUDE.md. No yes, no "probably not".
