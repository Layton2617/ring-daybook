---
name: ring-sessions
description: Oura meditation and breathing sessions of the last 7 days (length, mood, heart rate, HRV). An optional extra, off until turned on. Use for "meditation sessions", "breathing sessions", "my sessions".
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
- Session type: breathing, meditation, relaxation, nap, rest; any other type as written.
- Mood is the person's own rating in the Oura app, repeated as rated: bad, worse, same, good, great; none given is `—`.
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

## When something is missing

- Turned on, and no sessions in the 7 days:
  `Nothing recorded for sessions in these 7 days. Sessions are the meditation, breathing, relaxation, nap and rest sessions started in the Oura app; none started means none listed.`
  Then the Next line.

## Never

- Print a series, or give more of it than lowest, median and highest.
- Say what a session did: no "it calmed you", "it worked", "your HRV improved", "it helped you sleep". Numbers side by side only, never a cause.
- Put an adjective on a heart rate or HRV value, compare it with a range for other people, or set it against the sleep baseline as lower or higher than it "should" be.
- Read a state of mind from mood, type, how often they practise, or the numbers: no "stressed", "anxious", "calmer". Mood is repeated as they rated it.
- Recommend a practice as a remedy for anything.
- Asked what a value means for their health: the fixed sentence in CLAUDE.md.
