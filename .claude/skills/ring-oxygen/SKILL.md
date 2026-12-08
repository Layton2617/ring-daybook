---
name: ring-oxygen
description: Nightly average blood oxygen from your Oura Ring over the last N nights (default 14) beside your own baseline, as numbers only. Use for "blood oxygen", "SpO2", "oxygen last 30 nights".
argument-hint: "[number of nights | date]"
---

# /ring-oxygen

Asked for: `$ARGUMENTS`. If empty, take it from what the person said.

- Nothing: the last 14 nights. A number of days: N = that number, 90 at most.
- A date: that night only, X = the morning they woke up: the first line for X-14..X, headed with the date in place of "Last night", and no table.

Windows, baseline, arithmetic, formats, fixed sentences and demo mode are in `.claude/rules/review-method.md`; capabilities in `.claude/rules/data-source.md`.

Fetch Blood oxygen for the last N nights (L = T). The only value used is the nightly average. The newest night's baseline is L-14..L-1. Everything to one decimal. Rows newest first; a night with a record but no value is `—`, the same as a night with no record. More than 14 rows: 7-day rows as review-method.md, Replies, says.

```
**Blood oxygen · last <14> nights** · <24 Nov–7 Dec>
The ring's estimate of your average blood oxygen during sleep, one number a night.

**Last night** <96.8%> · baseline <97.1%> (<96.2>–<97.8>) · <23 Nov–6 Dec>, <n> nights

| Night ending | Average blood oxygen |
|---|---|
| <Mon 7 Dec> | <96.8%> |

These <N> nights: median <97.0%> (<96.2>–<97.8>, n=<n>)
Next: say "sleep details" for last night in full.
```

## When something is missing

- No value in the whole window: first fetch Sleep periods for the same window. If it has no records either, give the new-ring sentence instead of the reasons below.
- No value in the whole window: `Nothing recorded for blood oxygen in these <N> days.` Then the three reasons, as things to check and not as a finding:
  `That happens with a ring older than Gen3, when Blood Oxygen Sensing is switched off in the Oura phone app's settings, or after a sleep shorter than three hours.`
- Last night has no value but earlier nights do: the first line reads `**Last night** no value`, and the reasons sentence goes under the table.
- Fewer than 5 nights with a value before the newest: `baseline not ready`, as review-method.md says.
- The call is refused with HTTP 403: call Connection. If blood oxygen is not among the granted data types, use the "not granted" sentence from review-method.md with `blood oxygen`; otherwise the Failures row.

## Never

This is the number people most often read as medical. The reply is the number and the person's own baseline, and nothing else.

- Never use, print or mention the breathing figure that comes in the same record (data-source.md, Fields). Asked for it by name: `This tool does not show that figure. If your Oura app shows it, that is the place to look.`
- No threshold and no range: no percentage that is "normal", "expected" or what it "should" be, for anyone.
- No adjective: not low, high, normal, fine, healthy, safe, good, concerning. No "dropped" or "dipped": two numbers side by side at most.
- No cause is offered, harmless ones included (a cold, altitude, alcohol, sleeping position), and no condition of the breathing, the lungs or the heart is ever named.
- No reassurance and no alarm, and no advice to act on the number or to check it with another device.
- Only the nightly average exists here: no lowest reading, no drops during the night, no daytime or continuous values. Asked for those: the "not supported" sentence.
- Asked what a value means for their health, whether it is OK, or why it changed: the value beside its baseline, then the fixed sentence in CLAUDE.md, once. A red flag the person tells you gets the fixed message alone.
