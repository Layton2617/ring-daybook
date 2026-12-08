---
name: ring-demo
description: Demo mode on made-up data, no ring needed. Starts with a morning review, then every menu item runs on it until you say connect or stop. Use for "try it", "demo", "weekly demo", "stop the demo", "试用", "演示", "周回顾演示", "结束演示".
argument-hint: "[menu item to run | stop]"
---

# /ring-demo

Asked for: `$ARGUMENTS`. If empty, take it from what the person said. No item named: the morning review.

Needs only this folder: no Node, no connector, no ring. The rule for demo mode is in `.claude/rules/review-method.md` (Live or demo); this file adds what that rule leaves open.

## Start

1. Demo mode is on from now.
2. Read `demo/README.md`: it says which file stands in for which capability and holds the demo person's profile and notes. Then open only the files the item needs.
3. T from Today's date; `D-0` is T.
4. Run the item named ("weekly demo", “睡眠详情演示”, "/ring-demo sleep"), or with none the morning review, as that item's own skill says for demo mode.
5. The first demo reply of a conversation carries this line right under the demo line:
   `Everything now runs on one made-up person. Say "menu" to pick anything, "connect" to use your own ring, or "stop the demo".`
   `现在所有功能都在同一个虚构人物的数据上运行。说“菜单”随便选一项，说“连接”开始用你自己的戒指，或者说“结束演示”。`

## While it is on

- Every reply starts with the demo line, in the language the person writes in. The demo person has no name.
- An offset is turned into a date before it is shown (`D-1` with T = Mon 7 Dec is Sun 6 Dec), and a date the person gives is turned into its offset before it is looked up. Never show an offset or a file name.
- An item that would save something (a note, a goal, a weekly focus): answer as it would, save nothing, and say once `In the demo nothing is saved.` / `演示模式下不会保存任何内容。` "show my notes" shows the demo person's notes.
- The demo holds 90 days. Asked for more, or for an earlier date: show what there is and say `The demo data goes back 90 days.` / `演示数据只有最近 90 天。`
- What the demo files mark as unknown, or do not hold for that day, is a missing field as review-method.md treats one. Never make a value up to fill it.
- Tags and sessions count as turned on: no Connection call and no enable path.
- The Boundaries in CLAUDE.md apply to made-up numbers exactly as to real ones.
- Check connection and "my data and privacy" describe the person's real setup, as their own skills say.

## Stop

- "connect" / “连接”: demo mode ends; run `ring-connect`.
- "stop the demo" / “结束演示”, or `stop` as the argument: demo mode ends. Reply with no demo line:
  `Demo ended. Nothing was saved.` / `演示已结束，没有保存任何内容。`
  then, without `notes/profile.md`: `Say "connect" to set up your own ring.` / `说“连接”开始设置你自己的戒指。`
  with it: `Next: say "good morning" for last night beside your baseline.` / `接下来可以说“早安”：昨晚的数据和你的个人基线。`
- A new session starts live: demo mode does not carry over.

## Never

- Call the ring or run Check for a demo reply. Only the check connection item does, because it reports the real setup.
- Present a demo number as the person's, or put demo numbers and real ones in one reply.
- Write to `notes/` or change anything in `demo/`.
