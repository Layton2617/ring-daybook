---
name: ring-status
description: Checks your Oura Ring connection and prints a paste-safe status block, with which data types work or are not turned on and how to renew. Use for "check connection", "status", "it stopped working", "检查连接", "状态", "用不了了".
---

# /ring-status

Takes no argument. It works before a profile exists and when the connection is broken: that is what it is for. Capabilities, commands, scopes and Failures are in `.claude/rules/data-source.md`.

1. T from Today's date. Node version.
2. Connection, read as Status and scopes says. If the ring tools are not in this session, the connector does not answer: run Check for the token line instead, write `scopes: unknown` and skip step 3.
3. With a token that is present and not expired, count the records for T-2..T, all calls together: Readiness, Sleep score, Sleep periods, Activity, Workouts, Blood oxygen (nights that have a value), Tags and Sessions. Leave out any data type whose scope is known to be missing: for Tags and Sessions that is the usual case. A failed call goes on the `problem` line by its Failures entry.
4. Print the block in a code block, keys in English as below, and nothing else from the status result: no paths, no addresses, none of the connector's own suggestions.

```
ring-daybook status · <T>
node: <version | not found>
connector answers: <yes | no>
token: <present | missing>, expired: <yes | no>
scopes: <granted scope names | unknown>
records, <T-2>..<T>: readiness <n> · sleep score <n> · sleep periods <n> · activity <n> · workouts <n> · blood oxygen <n>
optional extra: tags <n | not turned on | unknown> · sessions <n | not turned on | unknown>
problem: <none | the "What you see" entry from Failures>   (a new ring with activity only is normal: write none and give its line under Nothing in these 3 days)
```

- A default data type whose scope is missing reads `not granted` in place of its count.
- Tags or Sessions without the scope read `not turned on`, never `0` and never "none". With scopes unknown, a count above zero is that count and zero is `unknown`.
- Activity with records while sleep and readiness have none is its own Failures row (new ring, or not synced): normal, not broken.

5. Under the block, in their language, only the lines that apply, in this order:

```
**Working:** <data types with records>
**Nothing in these 3 days:** <data type> (<why, from its Failures row; for workouts and sessions: nothing logged; for tags: nothing logged, or made in the current Oura app, which this tool may not read>)
**Not turned on:** tags, sessions. An optional extra that may not be available for your Oura application; ask me for the steps.
**Not in your connection:** <data type>. Renewing with every box ticked adds it.
**Cannot be read by this tool:** <the Not supported list from data-source.md, in plain words>
**To fix:** <the fix from Failures>
**Everything works.**
**To renew** (about once a month, or when it says expired): paste this into a terminal, then click Allow in the browser.
<the Re-authorize command in a copy block>
The block above is safe to paste into a GitHub issue: no secrets, no ring values.
```

```
**正常：** <有记录的数据类型>
**这 3 天没有记录：** <数据类型>（<原因，取自 Failures 对应的那一行；训练、冥想与呼吸练习：这几天没有记录；标签：这几天没有记录，或者是在现在的 Oura app 里添加的，这个工具可能读不到>）
**还没有开启：** 标签、冥想与呼吸练习。这是可选的额外功能，你的 Oura 应用不一定能用；需要的话跟我要开启步骤。
**连接里不包含：** <数据类型>。续期时把每一项都勾上就能补上。
**这个工具读不到：** <data-source.md 里 Not supported 列出的内容，用平常的话说>
**解决办法：** <Failures 里的 fix>
**一切正常。**
**续期**（大约每月一次，或提示过期时）：把下面这条命令粘贴到终端，再在浏览器里点“允许”。
<the Re-authorize command in a copy block>
上面这段状态信息可以放心贴到 GitHub issue 里：没有密钥，也没有戒指数值。
```

- "To fix" and "Everything works" exclude each other. Everything works means: a token that is not expired, the five default scopes, and at least one record.
- The renew command is Extra scopes instead of Re-authorize when `tag` or `session` is among the granted scopes: a plain Re-authorize would switch them off again. Say so in half a sentence.
- Never connected (the Failures row for missing application details): the fix is `say "connect my ring"` / `说“连接戒指”`, and the renew lines are left out. When the fix is itself the renew command, show the command once.
- They ask for the steps to turn tags and sessions on: the four steps of the enable path from data-source.md, each command in its own copy block exactly as written there.
- Last line when everything works: `Next: say "good morning" for last night beside your baseline.` / `接下来可以说“早安”：昨晚的数据和你的个人基线。` With a fix pending there is no next-step line.
- Demo mode does not change this item: it checks the real connection, and the reply starts without the demo line because nothing in it is made up. If the demo is on, add `The demo is still on; this is your real connection.` / `演示还开着；上面是你真实的连接状态。`

Never:

- show a ring value: counts only;
- copy a path, the redirect address, the Client ID or anything else from the status result beyond the block;
- call the connection fine because the status says ok: the counts in step 3 are the test;
- write "none" or "0" for a data type that is not turned on.
