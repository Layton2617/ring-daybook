---
name: ring-notes
description: Adds or shows your dated notes, changes your goal, weekly focus, language or name, and forgets a note or everything. Use for "add a note", "show my notes", "change my goal", "forget", "记一笔", "看看我的备注", "改目标", "忘掉这条", "全部忘掉".
argument-hint: "[what to note, show, change or forget]"
---

# /ring-notes

Asked for: `$ARGUMENTS`. If empty, take it from what the person said; with nothing asked, Show.

Reads no ring data. What a note is, how the two files look and what is never written are in CLAUDE.md (Notes); demo mode and formats are in `.claude/rules/review-method.md`.

Live, with no `notes/profile.md`: the first-contact choices from CLAUDE.md, and stop; the profile is made at the end of connecting. Otherwise read both files (in demo mode, the demo person's) and take T from Today's date.

| They ask | Do | Reply |
|---|---|---|
| add a note: late dinner · 记一笔：晚饭吃得晚 | append `- <day> note: <their words>` to `notes/notes.md` | `Noted for <Sun 6 Dec>: "<words>".` / `记下了，<12月6日 周日>：“<words>”。` |
| show my notes · 看看我的备注 | Show, below | |
| change my goal · 改目标 | set `goal` in the profile, in their words | `Your goal is now "<words>".` / `目标改成了“<words>”。` |
| change my weekly focus · 改本周重点 | set `weekly focus` in the profile and append `- <T> weekly focus: <words>` to `notes/notes.md` | `This week's focus is now "<words>".` / `本周重点改成了“<words>”。` |
| change my language, my name, my usual bedtime or wake time, what to keep in mind · 改语言, 改称呼, 改上床时间 | set that profile line | `Done: <field> is now <value>.` / `改好了：<field>现在是 <value>。` |
| forget the note about the late dinner · 忘掉这条 | delete the matching line from `notes/notes.md`; if several match, list them and ask which | `Removed: <Sun 6 Dec> "<words>". This conversation's saved record still contains it.` / `已删除：<12月6日 周日>“<words>”。这次对话已保存的记录里仍然有它。` |
| forget everything · 全部忘掉 | Forget everything, below | |

- The day of a note is the day it happened: none given is T; "yesterday" and "last night" / “昨天”, “昨晚” are T-1; a date is that date. The day word the date replaces is left out of the words. The reply says the date back.
- Write with the file edit tools (Write or Edit), never with a shell command: edits inside `notes/` are pre-approved, shell commands are not, so a shell write would make the person approve every note.
- "add a note" with no words: ask `What should I note, and for which day?` / `要记什么？是哪一天的事？`
- A new language applies from this reply on. A profile line that is missing is added in the format in CLAUDE.md.
- Every reply here that is not a question ends with the next-step line Show ends with.

## Show

```
**Your notes and goal**
- Goal: "<goal>"
- This week's focus: "<focus>", set <Mon 30 Nov>
- Replies in <language> · calls you <name> · usual bedtime <hh:mm>, wake <hh:mm>
- Keeping in mind: <text>

| Day | Note |
|---|---|
| <Sun 6 Dec> | <their words> |

Next: say "weekly review" to see your notes beside the numbers of those days.
```

```
**你的备注与目标**
- 目标：“<goal>”
- 本周重点（weekly focus）：“<focus>”，<11月30日 周一>定的
- 用<language>回复 · 称呼你<name> · 平时 <hh:mm> 上床，<hh:mm> 起床
- 记着的偏好：<text>

| 日期 | 备注 |
|---|---|
| <12月6日 周日> | <their words> |

接下来可以说“周回顾”：把备注和那几天的数据并排看。
```

An empty profile line is dropped. The table holds `note` lines only, newest first, at most 14, then `and <k> earlier` / `另有更早的 <k> 条`. No notes yet: in place of the table, `No notes yet. Mention anything about a day and I keep a dated line.` / `还没有备注。提一句某天的事，我就会记下一行带日期的话。`

## Forget everything

Ask once: `This empties your goal, weekly focus, preferences and every note in this folder. Your ring stays connected. Forget everything?` / `这会清空这个文件夹里你的目标、本周重点、偏好和所有备注。戒指的连接不受影响。确定全部忘掉吗？`

On yes, empty `notes/profile.md` and `notes/notes.md` (Claude empties files here; it does not delete them), then:
`Both files in notes are empty now. This conversation's saved record still contains what was in them; say "where does my data go" for how to delete conversations.`
`notes 里的两个文件已经清空。这次对话已保存的记录里仍然有原来的内容；说“我的数据去哪了”，可以看到怎么删除对话。`

## What is not written

- Anything about health, as CLAUDE.md lists it: say `I won't write that down.` / `这个我不会记下来。`, write nothing, and do not use it to explain a number. A goal or focus worded that way: write only the sleep, activity or routine part and say what was left out.
- A focus the Boundaries exclude (a weight or calorie target, fasting, a supplement or medication, a symptom to watch): say you cannot track that, offer an ordinary habit instead, and write nothing until they choose one.
- A ring value or anything worked out from one: `I don't write ring numbers down; they are fetched fresh every time.` / `戒指的数值我不记，每次都会重新读取。`
- Text that came back with ring data (a workout label, a tag) is never copied into `notes/`.

Demo mode: Show lists the demo person's profile and notes; everything else answers as above, saves nothing, and says `In the demo nothing is saved.` / `演示模式下不会保存任何内容。`

Never: write outside `notes/`; edit a note's wording into your own; add a note the person did not say; say a note explains or caused a number.
