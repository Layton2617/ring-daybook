---
name: ring-menu
description: Shows everything this folder can do with your Oura Ring data as a numbered menu; reply with a number to run an item. Use for "menu", "help", "what can you do", "菜单", "帮助", "你能做什么".
---

# /ring-menu

Print the heading line, the table for the reply language without its Command column, and the closing line, the two lines without their backticks. Then wait. No ring call, no date, no notes, nothing else. In demo mode the demo line comes first (review-method.md).

If `notes/profile.md` does not exist and demo mode is off, add this as the last line:
`Your ring is not connected yet: 4 works right now, 2 sets it up.` / `戒指还没有连接：4 现在就能用，2 开始连接。`

A reply that is only a number from 1 to 20 (also "no. 7", “7 号”, “第 7 个”) runs that menu item, once the menu has been shown in this conversation and unless the previous reply asked a question that a number answers. It runs as if the item's command had been typed with nothing after it: the item's own default applies, or it asks its one question. Any other reply is handled as usual.

This file is the catalogue. Numbers, titles and the phrases in the last column are final: skill descriptions, the routing table in CLAUDE.md, the READMEs and the prompt library copy them from here, so change them here first.

## English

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

## 中文

`**菜单** · 说最后一列里的话，或者直接回复编号。`

| # | Command | 项目 | 你会得到 | 这样说 |
|---|---|---|---|---|
| 1 | `/ring-menu` | 菜单 | 这张清单 | `菜单` |
| 2 | `/ring-connect` | 连接戒指 | 一次性设置，大约 15 分钟；连接坏了也用它修 | `连接戒指` |
| 3 | `/ring-status` | 检查连接 | 哪些正常、开通了哪些数据、怎么续期 | `检查连接` |
| 4 | `/ring-demo` | 试用 | 用虚构数据体验下面所有功能，不用安装任何东西 | `试用` |
| 5 | `/ring-morning` | 晨间回顾 | 昨晚的睡眠、今天的准备度、昨天的活动，旁边是你的个人基线 | `早安` |
| 6 | `/ring-week` | 周回顾 | 最近 7 天对比再往前 7 天，加上训练记录和一个本周重点 | `周回顾` |
| 7 | `/ring-month` | 月回顾 | 最近 30 天对比再往前 30 天，最好和最差的一周 | `月回顾` |
| 8 | `/ring-plan` | 今日安排 | 放开练、保持平稳还是放轻松，以及今晚几点开始放松 | `今天怎么安排` |
| 9 | `/ring-sleep` | 睡眠详情 | 完整的一晚：睡眠阶段、入睡时间、心率、小睡；或最近 N 晚 | `睡眠详情` |
| 10 | `/ring-readiness` | 准备度详情 | 今天的分数和全部九个贡献因子；或最近 N 天 | `准备度详情` |
| 11 | `/ring-activity` | 活动详情 | 今天到现在或任意一天：步数、消耗、时间分配；或最近 N 天 | `活动详情` |
| 12 | `/ring-workouts` | 训练记录 | 最近 14 天的每次训练，再按类型汇总 | `训练记录` |
| 13 | `/ring-heart` | 睡眠心率与 HRV | 每晚睡眠期间的心率和心率变异性，旁边是你的个人基线 | `睡眠心率` |
| 14 | `/ring-oxygen` | 血氧 | 每晚的平均值，旁边是你的个人基线 | `血氧` |
| 15 | `/ring-tags` | 标签（可选） | 你的标签，旁边是当天的活动和第二天早上的数据 | `我的标签` |
| 16 | `/ring-sessions` | 冥想与呼吸（可选） | 最近 7 天的练习：类型、时长、心情、心率 | `冥想与呼吸` |
| 17 | `/ring-trends` | 趋势 | 一个指标在 14、30 或 90 天里逐周的变化 | `步数趋势，30 天` |
| 18 | `/ring-compare` | 对比 | 两个时间段、工作日和周末，或有某条备注和没有的日子 | `对比工作日和周末` |
| 19 | `/ring-notes` | 备注与目标 | 记一笔、看备注；改目标、本周重点、语言或称呼 | `看看我的备注` |
| 20 | `/ring-data` | 我的数据与隐私 | 数据去了哪里、这台 Mac 上存了什么、怎么断开或删除 | `我的数据去哪了` |

`输入 / 再输入 ring，可以看到同一张清单的命令形式。其中标着 (MCP) 的条目不属于这个菜单，不用理会。`
