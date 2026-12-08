---
name: ring-heart
description: Heart rate and HRV during sleep from your Oura Ring, night by night beside your own baseline (default 14 nights). Daytime heart rate cannot be read. Use for "sleeping heart rate", "heart rate", "HRV".
argument-hint: "[number of nights | date]"
---

# /ring-heart

Asked for: `$ARGUMENTS`. If empty, take it from what the person said.

- Nothing: the last 14 nights. A number of days: N = that number, 90 at most.
- A date: that night only, X = the morning they woke up: the first block for X-14..X, headed with the date in place of "Last night", and no table.
- Daytime, workout or right-now heart rate: the fixed daytime heart rate sentence from review-method.md and nothing else.

Windows, baseline, arithmetic, formats, fixed sentences and demo mode are in `.claude/rules/review-method.md`; capabilities in `.claude/rules/data-source.md`.

## Fetch

- Sleep periods (range) for the last N nights (L = T): lowest heart rate and average HRV of each night, and the baseline of the newest night (L-14..L-1).
- Sleep night detail for the newest night: its average heart rate. One value, no baseline; never fetched for the other nights.
- Readiness for the same day alone: the resting heart rate and HRV balance contributors, which are 1–100 scores.

Rows newest first. More than 14 rows: 7-day rows as review-method.md, Replies, says.

```
**Sleeping heart rate and HRV · last <14> nights** · <24 Nov–7 Dec>
Ring estimates, measured while you sleep. This tool cannot read daytime heart rate.

**Last night** · baseline <23 Nov–6 Dec>, <n> nights
- Lowest heart rate <v> bpm · baseline <med> (<lo>–<hi>)
- Average HRV <v> ms · baseline <med> (<lo>–<hi>)
- Average heart rate <v> bpm · this night only
- In today's readiness, as 1–100 scores: resting heart rate <v> · HRV balance <v>

| Night ending | Lowest heart rate | Average HRV |
|---|---|---|
| <Mon 7 Dec> | <v> bpm | <v> ms |

These <N> nights: lowest heart rate <med> bpm (<lo>–<hi>, n=<n>) · average HRV <med> ms (<lo>–<hi>, n=<n>)
Next: say "blood oxygen" for your nightly average beside your own baseline.
```

## When something is missing

- Last night has no record but earlier nights do: in place of the first block, the "last night is not here yet" sentence with `sleeping heart rate`; the table follows with that night as `—`.
- A date with no record: `The ring has no night on record for <Thu 3 Dec>.`
- Fewer than 5 baseline nights, a new ring, or no records at all: as review-method.md says.
- The person notices a figure differs from the Oura app: data-source.md, Days, explains it.

## Never

These are the numbers people most often read as medical. The reply is the number and the person's own baseline, and nothing else.

- No adjective for a value or for its distance from the baseline: not low, high, good, poor, elevated, normal, healthy, fine, athletic, "in range", "nothing unusual". Neither direction is called better or worse.
- No range or typical value for people in general, or for an age, a sex or a fitness level.
- No cause for a level or a change, harmless ones included: not illness, stress, alcohol, caffeine, training, a late meal or heat. No heart condition or rhythm is ever named.
- No reassurance and no alarm: never "nothing to worry about", never "worth keeping an eye on".
- No "rising" or "falling" here. Whether a number moved over weeks is the trends item, by its noise rule.
- Never estimate daytime, workout or right-now heart rate from sleep values, and never read the series that come with the detail record.
- The two readiness contributors never get a unit.
- Asked what a value means for their health, why it changed, or whether to worry: the value beside its baseline, then the fixed sentence in CLAUDE.md, once. A red flag the person tells you gets the fixed message alone.
