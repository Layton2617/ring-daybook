# Prompt library

Everything ring-daybook can do with your Oura Ring data, with the exact words to say. Open this folder in Claude, copy a phrase, press Return. Nothing here has to be memorised: say `menu` at any time and answer with a number.

- Change the date, the number of days or the metric in a phrase to suit you. "yesterday", "last Saturday" and "3 Dec" all work as dates.
- Every item is also a command: type `/` and then `ring` to see them. Entries in that list marked (MCP) come from the connector, not from this folder: ignore them.
- Most replies end with one suggested next phrase, so you can also just follow those.
- Ring values are estimates from a consumer device, shown beside your own recent numbers. This is a general wellness tool: it does not diagnose, and it does not tell you whether a number is good or bad for your health.
- "Baseline" is the median of your previous 14 days (line those days' values up from smallest to largest; the one in the middle), with the lowest and highest of that stretch in brackets. A "contributor" is one of the 1–100 scores Oura gives to the parts that make up a score.

Contents: [Start here](#start-here) · [The menu, item by item](#the-menu-item-by-item) · [Routines](#routines) · [What it will not answer](#what-it-will-not-answer-and-what-to-ask-instead) · [Not available](#not-available)

## Start here

The five things to say in your first week.

**1. See what it does, on made-up data. Nothing to install.**

```text
try it
```

**2. Connect your own ring. Once, about 15 minutes; Claude walks you through it.**

```text
connect my ring
```

**3. Each morning, after the Oura app on your phone has synced.**

```text
good morning
```

**4. Whenever you wonder what else there is.**

```text
menu
```

**5. At the end of the week.**

```text
weekly review
```

## The menu, item by item

Outside the demo, items 5 to 18 need **the standard connection**: your ring connected through item 2 with all five boxes ticked, last night synced in the Oura app on your phone, and, for a Gen3 or later ring, an active Oura Membership. "Needs" below lists what an item needs on top of that.

### 1. Menu

The numbered list of everything below. Answer with a number to run that item.

Command: `/ring-menu`

```text
menu
```

```text
help
```

```text
what can you do
```

After the menu has been shown once, a number is enough:

```text
7
```

- **Reads:** nothing from your ring.
- **Needs:** nothing. It works before you connect.
- **Will not:** run anything until you pick.

### 2. Connect your ring

One-time setup, about 15 minutes, one step per message. It also repairs a broken connection: it skips whatever is already done.

Command: `/ring-connect`

```text
connect my ring
```

```text
connect
```

When Claude asked you to restart it in the middle of setup, start the new session with:

```text
continue
```

When the connection broke:

```text
connect my ring again
```

- **Reads:** three days of readiness to confirm the connection works, then your first morning review.
- **Needs:** a Mac, your Oura account, about 15 minutes, and Node.js (Claude helps you install it). You create your own Oura application and tick five boxes there: daily, heartrate, personal, workout, spo2. A Gen3 or later ring needs an active Oura Membership.
- **Will not:** ask for your Client Secret or your Mac password in the chat. It does not turn on tags and sessions; those are an optional extra (items 15 and 16).

### 3. Check connection

What works, which data types are turned on, and how to renew. The block it prints is safe to paste into a GitHub issue: no secrets, no ring values.

Command: `/ring-status`

```text
check connection
```

```text
status
```

```text
it stopped working
```

```text
check connection: are tags and sessions turned on?
```

```text
check connection: how do I renew it?
```

- **Reads:** the state of the connection, which permissions Oura granted, and how many records came back for the last few days. Counts only.
- **Needs:** nothing. It works when the connection is broken; that is what it is for.
- **Will not:** show ring values, secrets or file paths.

### 4. Try it

Made-up data instead of your ring. `try it` starts with a morning review; after it, every item on the menu runs on the same made-up person until you say `connect` or `stop the demo`. Each reply is marked as a demo.

Command: `/ring-demo`, optionally followed by the item to run

```text
try it
```

```text
demo
```

Any item with "demo" after it starts the demo and runs that item:

```text
weekly demo
```

```text
sleep details demo
```

```text
my tags demo
```

```text
stop the demo
```

- **Reads:** the made-up files in the `demo` folder. Nothing from your ring.
- **Needs:** nothing: no ring, no Node.js, no connection.
- **Will not:** save anything to your notes, or mix demo numbers with yours.

### 5. Morning review

Last night's sleep, today's readiness and yesterday's activity, each beside your baseline of the previous 14 days, with at most one small suggestion for today.

Command: `/ring-morning`

```text
good morning
```

```text
morning review
```

```text
how did I sleep
```

```text
morning review demo
```

It ends by asking whether anything from yesterday is worth noting. Answer in your own words, for example:

```text
yesterday: late dinner, two drinks
```

- **Reads:** last night's sleep score, total sleep, bedtime and wake time, sleep efficiency, average HRV and lowest heart rate; today's readiness and its two lowest contributors; yesterday's activity score, steps and active calories; and the 14 days before, for your baseline.
- **Needs:** the standard connection. Open the Oura app first so last night has synced. With fewer than five days of history it says "baseline not ready" and just reports the values.
- **Will not:** show an older night as last night, or tell you why a number moved.

### 6. Weekly review

The last 7 complete days against the 7 before: what moved, what held, the week's workouts, your notes beside the days they belong to, and one focus for the coming week.

Command: `/ring-week`

```text
weekly review
```

```text
how was my week
```

```text
weekly review: what moved and what held
```

```text
weekly demo
```

It ends by proposing a focus. Answer, for example:

```text
yes, that works
```

```text
I'd rather make it: lights out by 23:30
```

- **Reads:** fifteen days of sleep score, nightly sleep, readiness, activity and workouts, and your notes.
- **Needs:** the standard connection, and at least four days with data in each week; otherwise a line reads "not compared".
- **Will not:** say that one thing caused another, or accept a focus about weight, calories, fasting, supplements, medication or symptoms.

### 7. Monthly review

The last 30 complete days against the 30 before: medians, the best and worst weeks, what moved, and your notes alongside.

Command: `/ring-month`

```text
monthly review
```

```text
how was my month
```

```text
monthly review: best and worst weeks
```

```text
monthly review: what moved and what held
```

- **Reads:** about two months of sleep score, nightly sleep, readiness and activity, and your notes.
- **Needs:** the standard connection and about two months of history. With less, the older month reads "not compared".
- **Will not:** say that one thing caused another, or call a month healthy or unhealthy.

### 8. Plan for today

One of three plain suggestions for today's training load (go for it, keep it steady, take it easy), from today's readiness and last night beside your own baseline and your goal. Plus a time to start winding down tonight, worked out from your usual bedtime.

Command: `/ring-plan`

```text
plan my day
```

```text
should I train today
```

```text
when should I wind down
```

```text
plan my day demo
```

- **Reads:** today's readiness, last night's sleep and the 14 days before for your baseline; your goal and usual bedtime from your notes.
- **Needs:** the standard connection with last night synced, and the goal and usual bedtime you gave at setup (item 19 changes them).
- **Will not:** say anything about illness, injury, pregnancy, a medical condition or recovering from one: mention any of these and it gives the numbers without a suggestion. No training programme, no calorie advice.

### 9. Sleep in detail

One night in full: sleep stages, time to fall asleep, time in bed, efficiency, HRV, lowest and average heart rate, breathing rate, naps and the seven sleep-score contributors. Last night unless you name a date. With a number of days, a night-by-night table instead.

Command: `/ring-sleep`, optionally followed by a date or a number of days, e.g. `/ring-sleep 14`

```text
sleep details
```

```text
sleep details for last Saturday
```

```text
sleep stages last night
```

```text
how much deep sleep and REM did I get last night
```

```text
any naps yesterday?
```

```text
breathing rate last night
```

```text
sleep over the last 14 days
```

- **Reads:** for one night: bedtime, wake time, time in bed, total sleep, efficiency, time in deep, REM and light sleep and awake, time to fall asleep, average HRV, lowest and average heart rate, breathing rate, naps, and the sleep score with its seven contributors. For a number of days: sleep score, total sleep, bedtime and wake time, and efficiency per night.
- **Needs:** the standard connection.
- **Will not:** give a baseline or a trend for stages, time to fall asleep, time in bed, breathing rate or average heart rate: those are read one night at a time. It does not draw the minute-by-minute stage chart, and it does not say whether an amount is enough.

### 10. Readiness in detail

Today's readiness score with all nine contributors in plain words, and the temperature deviation as a number. Or the last N days as a table. A contributor is a score from 1 to 100, not the measurement itself: "resting heart rate 78" is a score, not 78 beats per minute.

Command: `/ring-readiness`, optionally followed by a date or a number of days, e.g. `/ring-readiness 14`

```text
readiness details
```

```text
readiness details for last Saturday
```

```text
readiness contributors
```

```text
temperature deviation
```

```text
readiness over the last 14 days
```

```text
readiness over the last 30 days
```

- **Reads:** the readiness score, its nine contributors (activity balance, body temperature, HRV balance, previous day activity, previous night, recovery index, resting heart rate, sleep balance, sleep regularity) and the temperature deviation.
- **Needs:** the standard connection with last night synced.
- **Will not:** say what a temperature deviation means, or name a reason for a low contributor.

### 11. Activity in detail

Today so far, or any day you name: activity score, steps, calories, distance, the six activity contributors, how the day's time was split, and inactivity alerts. Or the last N days as a table.

Command: `/ring-activity`, optionally followed by a date or a number of days, e.g. `/ring-activity 14`

```text
activity details
```

```text
steps today
```

```text
activity details for yesterday
```

```text
activity details for last Saturday
```

```text
sitting time today
```

```text
activity over the last 14 days
```

- **Reads:** activity score, steps, active and total calories and walking distance. For one day also the six contributors, the time spent in high, medium and low activity, sedentary, resting and not wearing the ring, inactivity alerts, and Oura's daily target.
- **Needs:** the standard connection. Oura's activity day runs from 4 a.m. to 4 a.m., and today is always "so far": it is never counted into your baseline.
- **Will not:** set calorie or weight targets, or give a baseline for the time split (it is read one day at a time).

### 12. Workouts

Each workout of the last 14 days, then totals by type (how many, total time, calories, distance) and the mix of intensities.

Command: `/ring-workouts`, optionally followed by a number of days, e.g. `/ring-workouts 30`

```text
my workouts
```

```text
training log
```

```text
my workouts, last 7 days
```

```text
my workouts, last 30 days
```

- **Reads:** for each workout: type, intensity, calories, distance, start and end time, where it came from, and the label you typed, if any.
- **Needs:** the standard connection, and workouts that Oura knows about: detected by the ring, logged in the Oura app, or imported from another app.
- **Will not:** show heart rate during a workout (this tool cannot read it), or write a training programme.

### 13. Sleeping heart rate and HRV

Your lowest heart rate and average HRV during sleep, night by night over the last 14 days, beside your own baseline.

Command: `/ring-heart`, optionally followed by a number of nights or a date, e.g. `/ring-heart 30`

```text
sleeping heart rate
```

```text
HRV
```

```text
heart rate
```

```text
sleeping heart rate, last 7 days
```

```text
heart rate and HRV, last 30 days
```

- **Reads:** each night's lowest heart rate and average HRV; for the newest night also its average heart rate, and the resting heart rate and HRV balance scores from that day's readiness.
- **Needs:** the standard connection. The figures can differ slightly from the Oura app, which averages over longer intervals.
- **Will not:** read your heart rate during the day or during a workout: this tool cannot. No "normal" ranges, and no opinion on what a value means for your health.

### 14. Blood oxygen

The nightly average blood oxygen over the last 14 days beside your own baseline. Numbers only.

Command: `/ring-oxygen`, optionally followed by a number of nights or a date, e.g. `/ring-oxygen 30`

```text
blood oxygen
```

```text
SpO2
```

```text
blood oxygen last night
```

```text
blood oxygen, last 7 days
```

```text
blood oxygen, last 30 days
```

- **Reads:** one average per night, and nothing else.
- **Needs:** a Gen3 or later ring, Blood Oxygen Sensing switched on in the Oura phone app's settings, a sleep of at least three hours, and the spo2 box ticked at setup (one of the five).
- **Will not:** compare you with a "normal" range, or call a value fine, low or high.

### 15. Tags (optional extra)

The tags you entered in the Oura app over the last 14 days, each beside that day's activity and the next morning's sleep and readiness.

Command: `/ring-tags`, optionally followed by a number of days (31 at most), e.g. `/ring-tags 30`

```text
my tags
```

```text
tags
```

```text
my tags, last 7 days
```

```text
my tags, last 30 days
```

```text
my tags: how do I turn them on?
```

- **Reads:** each tag, its time and any text you typed with it; that day's activity; the next morning's sleep and readiness.
- **Needs:** the optional extra, which is off by default and may not be available for your Oura application. The first time you ask, Claude gives you the steps: tick `tag` and `session` on your Oura application, paste one command, allow in the browser. It reads Oura's older tag list, so tags made in the current Oura app may not appear.
- **Will not:** say or imply that a tag caused what followed, or guess what a tag means.

### 16. Meditation and breathing (optional extra)

The sessions you started in the Oura app in the last 7 days: type, length, mood, and heart rate and HRV during the session.

Command: `/ring-sessions`, optionally followed by the date the 7 days should end on

```text
meditation sessions
```

```text
breathing sessions
```

```text
my sessions
```

```text
my sessions, the week before
```

```text
meditation sessions: how do I turn them on?
```

- **Reads:** for each session: type (meditation, breathing, relaxation, nap or rest), start, end, length, the mood you picked, and the lowest and highest heart rate and HRV during it.
- **Needs:** the same optional extra as item 15 (one switch turns on both), and sessions you actually started in the Oura app.
- **Will not:** go back more than 7 days at a time, print the individual readings, or say whether a session "worked".

### 17. Trends

One metric over 14, 30 or 90 days: weekly medians, the highest and lowest day, and whether it moved or held between the oldest and the newest week. Name the metric and the length: with no length it takes 30 days, with no metric it takes steps.

Works for: sleep score, total sleep, sleep efficiency, bedtime, HRV, lowest heart rate, readiness, temperature deviation, activity score, steps, active calories, distance, blood oxygen.

Command: `/ring-trends`, optionally followed by the metric and the days, e.g. `/ring-trends steps 30`

```text
steps trend, 30 days
```

```text
sleep score trend, 90 days
```

```text
total sleep trend, 30 days
```

```text
HRV trend, 30 days
```

```text
lowest heart rate trend, 90 days
```

```text
readiness trend, 14 days
```

```text
bedtime trend, 30 days
```

```text
blood oxygen trend, 30 days
```

- **Reads:** that one metric for every day of the window.
- **Needs:** the standard connection and at least two weeks of history; blood oxygen also needs what item 14 needs.
- **Will not:** trend what is read one night or one day at a time (sleep stages, time to fall asleep, breathing rate, average heart rate, the activity time split), forecast, or call a direction healthy or unhealthy.

### 18. Compare

Two sets of days side by side, as medians with the number of days in each: two periods, weekdays against weekends, before and after a date, or days with a given note or tag against days without.

Command: `/ring-compare`, optionally followed by what to compare; with nothing after it, weekdays and weekends

```text
compare weekdays and weekends
```

```text
compare the last 14 days with the 14 days before
```

```text
compare the 14 days before and after 15 Nov
```

```text
compare days with the note "late dinner" against days without
```

With tags turned on (item 15):

```text
compare days with the tag "late meal" against days without
```

- **Reads:** sleep score, total sleep, sleep efficiency, HRV, lowest heart rate, readiness, activity score and steps for both sets of days (name the metrics you want and it shows only those); your notes, or your tags.
- **Needs:** the standard connection and at least four days with data on each side; with fewer it says "not enough to compare". Comparing by note needs notes (item 19) and leaves out the days before you started using this tool; comparing by tag needs item 15.
- **Will not:** say or imply that one thing caused another. It sets the numbers side by side and stops there.

### 19. Notes and goal

Add or show notes; change your goal, weekly focus, reply language or name; forget one note or all of them. You do not need a phrase to add a note: mention something about a day ("got home late from a work trip") and Claude keeps a dated line. Your name and your usual bedtime and wake time change the same way as the language: `change my name to Sam`, `change my usual bedtime to 23:00`.

Command: `/ring-notes`

```text
add a note: late dinner
```

```text
add a note for yesterday: long flight
```

```text
show my notes
```

```text
change my goal: a steadier bedtime
```

```text
change my weekly focus: lights out by 23:30
```

```text
change my language to English
```

```text
forget the note about the late dinner
```

```text
forget everything
```

- **Reads:** nothing from your ring. Only the two files in the `notes` folder.
- **Needs:** setup finished (item 2), which is when your profile is created. No ring data is fetched.
- **Will not:** write down ring values or anything about your health: illnesses, injuries, pregnancy, mental health, medication, supplements, symptoms, test results or body weight. Forgetting removes a line from `notes` (forgetting everything asks you first); the saved record of the conversation still contains it.

### 20. My data and privacy

Where your data goes, what is kept on this Mac, how to disconnect, how to delete everything, and where the model-training switch is.

Command: `/ring-data`

```text
where does my data go
```

```text
privacy
```

```text
what is stored on this Mac
```

```text
privacy: where is the model-training switch?
```

```text
disconnect
```

```text
delete everything
```

- **Reads:** nothing from your ring.
- **Needs:** nothing.
- **Will not:** disconnect without asking you to confirm first, or delete anything outside this folder for you: it gives you the steps. It cannot delete Claude's own saved conversations or Anthropic's copy; it tells you how.

## Routines

Ready sequences. Say each phrase, read the reply, then say the next.

**Every morning**

1. Open the Oura app on your phone and let it sync.
2. `good morning`
3. If anything is worth noting, answer its last question: `yesterday: late dinner`
4. `plan my day`

**Sunday evening**

1. `weekly review`
2. Answer its question about the focus: `yes, that works`
3. `my workouts, last 7 days`
4. `compare weekdays and weekends`

**First of the month**

1. `monthly review`
2. `sleep score trend, 90 days`
3. `steps trend, 90 days`
4. `show my notes`
5. Only if it has changed: `change my goal: a steadier bedtime`
6. `check connection` (about once a month the connection needs renewing)

**After a trip**

1. `add a note for yesterday: flew home, long travel day`
2. `sleep over the last 7 days`
3. `readiness over the last 7 days`
4. A week later, with the day you got back: `compare the 7 days before and after 1 Dec`

**Starting a new training block**

1. `change my goal: run three times a week`
2. `my workouts, last 30 days`
3. `readiness over the last 14 days`
4. On each training day: `should I train today`
5. Each week: `weekly review`
6. After four weeks: `compare the last 28 days with the 28 days before`

**A bad night**

1. `sleep details`
2. `add a note for yesterday: worked late, screens until midnight`
3. `plan my day`
4. `sleep over the last 7 days`

The ring cannot tell you why a night went badly. The note is what makes the next weekly review useful.

**Before a big day**

1. The evening before: `when should I wind down`
2. `sleep over the last 7 days`
3. On the morning: `good morning`
4. `plan my day`

## What it will not answer, and what to ask instead

It is a general wellness tool. It gives your numbers beside your own baseline; it does not diagnose, reassure or explain causes. The nearest thing it can do:

| You may want to ask | Say this instead | What you get |
|---|---|---|
| Is my heart rate normal? Is my HRV too low? | `sleeping heart rate` | Each night's number beside your own baseline. No "normal" ranges |
| Is my blood oxygen too low? | `blood oxygen` | The nightly average beside your own baseline, with no judgement |
| Why is my temperature up? | `temperature deviation` | The number. The ring cannot tell you why |
| Am I sick? Am I pregnant? Do I need a doctor? | (nothing) | Not something ring data can answer, and it will not pick a number for you. If you feel unwell or it keeps worrying you, ask a doctor |
| Tell me I'm fine. Is everything OK? | (nothing) | Ring data cannot tell you that. `good morning` shows today's numbers beside your baseline, without a verdict |
| Do I have sleep apnea? Is this a heart problem? | (nothing) | It never names a condition. `sleeping heart rate` or `breathing rate last night` gives the number only |
| Am I getting enough deep sleep? | `sleep details` | The time in each stage for one night. No "enough", no "normal" |
| Is my breathing rate OK? | `breathing rate last night` | The number for that night, nothing more |
| Did the late dinner ruin my sleep? | `compare days with the note "late dinner" against days without` | Both sets of days side by side. It never says one caused the other |
| Am I overtraining? Can I train through an injury? | `my workouts, last 30 days` then `readiness over the last 14 days` | Your training and readiness as numbers. The day plan is for an ordinary day; an injury is a question for a professional |
| Should I train while I'm ill or pregnant? | (nothing) | The day plan is for an ordinary day; mention either and it gives numbers without a suggestion |
| How many calories should I eat? What should I weigh? | `activity details` | What the ring estimates you burned. No targets, deficits or fasting plans |
| Should I take melatonin or magnesium? | `when should I wind down` | A wind-down time from your usual bedtime. Nothing about supplements or medication |
| Am I stressed, anxious or depressed? | (nothing) | It does not infer a state of mind, and it cannot read Oura's stress data |
| Remember that I'm pregnant / on medication | (nothing) | It does not write health details down or use them |
| What does this symptom or lab result mean? | (nothing) | Not something ring data can answer. Ask a doctor |
| Can you write a summary for my doctor? | (nothing) | It does not compile one. Show your doctor the trends in the Oura app |

If you tell it about something urgent (chest pain, fainting, trouble breathing, thoughts of harming yourself), it replies only that you should contact a doctor or your local emergency number, with no numbers at all.

## Not available

These cannot be read with this tool. If your Oura app shows them, that is the place to look.

| Data | Why |
|---|---|
| Heart rate during the day or during a workout | The connector can only ask Oura for whole dates and gets back a small slice that does not cover a day. Heart rate and HRV during sleep are available instead (item 13) |
| Stress, resilience | The connector has no way to read them |
| Cardiovascular age, VO2 max | The connector has no way to read them |
| Oura's bedtime recommendation | The connector has no way to read it. Item 8 works out a wind-down time from your own usual bedtime instead |
| Rest mode, ring battery | The connector has no way to read them |
| Tags in Oura's newer format | The connector reads only the older tag list, so tags made in the current Oura app may not appear (item 15) |
| Blood oxygen through the night, minute by minute | Oura does not offer it. The nightly average is available (item 14) |
| Raw, beat-by-beat HRV | Oura does not offer it. The nightly average is available (item 13) |
| The minute-by-minute sleep stage chart | Only the totals per stage are used (item 9) |
| Age, height, weight, sex, email | Blocked on purpose: nothing here needs them |
