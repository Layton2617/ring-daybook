---
name: ring-menu
description: Shows everything this folder can do with your Oura Ring data as a numbered menu; reply with a number to run an item. Use for "menu", "help", "what can you do".
---

# /ring-menu

Print the heading line, the table without its Command column, and the closing line, the two lines without their backticks. Then wait. No ring call, no date, no notes, nothing else. In demo mode the demo line comes first (review-method.md).

If `notes/profile.md` does not exist and demo mode is off, add this as the last line:
`Your ring is not connected yet: 4 works right now, 2 sets it up.`

A reply that is only a number from 1 to 20 (also "no. 7") runs that menu item, once the menu has been shown in this conversation and unless the previous reply asked a question that a number answers. It runs as if the item's command had been typed with nothing after it: the item's own default applies, or it asks its one question. Any other reply is handled as usual.

This file is the catalogue. Numbers, titles and the phrases in the last column are final: skill descriptions, the routing table in CLAUDE.md, the README and the prompt library copy them from here, so change them here first.

## Menu

`**Menu** · say the words in the last column, or just reply with the number.`

| # | Command | Item | What you get | Say |
|---|---|---|---|---|
| 1 | `/ring-menu` | Menu | This list | `menu` |
| 2 | `/ring-connect` | Connect your ring | One-time setup, about 15 minutes; also repairs a broken connection | `connect my ring` |
| 3 | `/ring-status` | Check connection | What works, which data types are on, how to renew | `check connection` |
| 4 | `/ring-demo` | Try it | Everything below on made-up data; nothing to install | `try it` |
| 5 | `/ring-morning` | Morning review | Last night, today's readiness and yesterday's activity beside your baseline | `good morning` |
| 6 | `/ring-week` | Weekly review | The last 7 days against the 7 before, your workouts, one focus for the week | `weekly review` |
| 7 | `/ring-month` | Monthly review | The last 30 days against the 30 before, best and worst weeks | `monthly review` |
| 8 | `/ring-plan` | Plan for today | Go for it, keep it steady or take it easy; and when to wind down tonight | `plan my day` |
| 9 | `/ring-sleep` | Sleep in detail | One night in full: stages, time to fall asleep, heart rate, naps; or the last N nights | `sleep details` |
| 10 | `/ring-readiness` | Readiness in detail | Today's score with all nine contributors; or the last N days | `readiness details` |
| 11 | `/ring-activity` | Activity in detail | Today so far or any day: steps, calories, how the time was spent; or the last N days | `activity details` |
| 12 | `/ring-workouts` | Workouts | Each workout of the last 14 days, then totals by type | `my workouts` |
| 13 | `/ring-heart` | Sleeping heart rate and HRV | Heart rate and HRV during sleep, night by night, beside your baseline | `sleeping heart rate` |
| 14 | `/ring-oxygen` | Blood oxygen | The nightly average beside your own baseline | `blood oxygen` |
| 15 | `/ring-tags` | Tags (optional extra) | Your tags beside that day's activity and the next morning | `my tags` |
| 16 | `/ring-sessions` | Meditation and breathing (optional extra) | Sessions of the last 7 days: type, length, mood, heart rate | `meditation sessions` |
| 17 | `/ring-trends` | Trends | One metric over 14, 30 or 90 days, week by week | `steps trend, 30 days` |
| 18 | `/ring-compare` | Compare | Two periods, weekdays and weekends, or days with and without a note | `compare weekdays and weekends` |
| 19 | `/ring-notes` | Notes and goal | Add or show notes; change your goal, weekly focus, language or name | `show my notes` |
| 20 | `/ring-data` | My data and privacy | Where your data goes, what is kept on this Mac, how to disconnect or delete | `where does my data go` |

`Typing / and then ring shows the same list as commands. Entries there marked (MCP) are not part of this menu: ignore them.`
