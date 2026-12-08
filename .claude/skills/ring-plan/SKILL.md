---
name: ring-plan
description: Plan for today from readiness and last night's sleep against your baseline. Go for it, keep it steady or take it easy, plus a wind-down time. Use for "plan my day", "should I train today".
---

# /ring-plan

Takes no argument: it is always today. It is about training load and bedtime on an ordinary day, nothing else.

Windows, baseline, arithmetic, formats, fixed sentences and demo mode are in `.claude/rules/review-method.md`; capabilities in `.claude/rules/data-source.md`.

Fetch Readiness, Sleep score and Sleep periods for T-14..T. The values are the records with day = T; the baseline days are T-14..T-1. From the profile: goal, weekly focus, usual bedtime.

## Training load

A value is *under* its baseline when it sits below the baseline median by at least the size Moved or held gives that metric. A value with no record or no baseline is not under. Pick the first that fits:

1. **Take it easy**: readiness is under.
2. **Go for it**: readiness is at or above its baseline median, and neither sleep score nor total sleep is under.
3. **Keep it steady**: everything else.

The sentence under the numbers is fixed. When the goal or weekly focus names a sport or a kind of training, put that in place of "session" and change nothing else.

- Go for it: `If a harder or longer session is planned, today has room for it.`
- Keep it steady: `A usual session at your usual effort fits today.`
- Take it easy: `Something light fits today: an easy session, a walk, or a day off.`

## Tonight

Wind-down time = the profile's usual bedtime minus one hour. Beside it, the median bedtime of the baseline nights from the ring. No usual bedtime in the profile: use the ring's median and say `your median bedtime` in place of "your usual bedtime". Neither: leave the section out and ask when they usually go to bed; the answer goes in the profile.

## Reply

```
**Plan for today · <Mon 7 Dec>**
Ring estimates beside your baseline: the median of the previous 14 days (lowest–highest). The suggestion is an option for an ordinary day.

**Training load: <Go for it | Keep it steady | Take it easy>** · baseline <23 Nov–6 Dec>, <n> days
- Readiness <v> · baseline <med> (<lo>–<hi>)
- Sleep score <v> · baseline <med> (<lo>–<hi>)
- Total sleep <v> · baseline <med> (<lo>–<hi>)
<the sentence for that choice>

**Tonight:** start winding down at <22:30>, an hour before your usual bedtime of <23:30>. Median bedtime on the ring, <n> of the last 14 nights: <23:50>.
Next: say "readiness details" for the nine contributors behind today's score.
```

- Readiness baseline not ready: no choice is made. The heading reads `**Training load**`, the numbers carry `baseline not ready` as review-method.md writes it, and the sentence is `There is no suggestion until your baseline is ready.` Tonight stays.
- No record with day = T: in place of the Training load section, the "last night is not here yet" sentence (phrase: "plan my day"). Tonight stays. Never plan from an earlier day.
- New ring: the new-ring sentence, then Tonight if the profile has a usual bedtime. No records at all: run the check connection item.
- The request, or anything the person said earlier in this conversation, mentions being ill, hurt or in pain, pregnancy, a diagnosed condition, medication, a doctor's instruction about exercise, or coming back from any of these: make no choice. Heading as in the first case, the numbers, then `This plan is for an ordinary day and cannot weigh that. The numbers above are today's beside your baseline.` With no numbers to show (new ring, or last night not here yet), give that case's sentence in place of the numbers and leave out the second sentence. Do not write what they said to `notes/`. CLAUDE.md's red-flag messages come first when they apply. Tonight stays.
- Demo mode: the same plan from the demo files.
- Never: mention illness, injury, overtraining syndrome or recovering from a condition; say training is safe or unsafe, or that the body needs rest; give a pace, heart-rate zone, duration, distance, calorie or weight figure; explain why a number is under; show the sizes used.
