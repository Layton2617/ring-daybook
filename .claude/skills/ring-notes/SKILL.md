---
name: ring-notes
description: Adds or shows your dated notes, changes your goal, weekly focus, language or name, and forgets a note or everything. Use for "add a note", "show my notes", "change my goal", "forget".
argument-hint: "[what to note, show, change or forget]"
---

# /ring-notes

Asked for: `$ARGUMENTS`. If empty, take it from what the person said; with nothing asked, Show.

Reads no ring data. What a note is, how the two files look and what is never written are in CLAUDE.md (Notes); demo mode and formats are in `.claude/rules/review-method.md`.

Live, with no `notes/profile.md`: the first-contact choices from CLAUDE.md, and stop; the profile is made at the end of connecting. Otherwise read both files (in demo mode, the demo person's) and take T from Today's date.

| They ask | Do | Reply |
|---|---|---|
| add a note: late dinner | append `- <day> note: <their words>` to `notes/notes.md` | `Noted for <Sun 6 Dec>: "<words>".` |
| show my notes | Show, below | |
| change my goal | set `goal` in the profile, in their words | `Your goal is now "<words>".` |
| change my weekly focus | set `weekly focus` in the profile and append `- <T> weekly focus: <words>` to `notes/notes.md` | `This week's focus is now "<words>".` |
| change my language, my name, my usual bedtime or wake time, what to keep in mind | set that profile line | `Done: <field> is now <value>.` |
| forget the note about the late dinner | delete the matching line from `notes/notes.md`; if several match, list them and ask which | `Removed: <Sun 6 Dec> "<words>". This conversation's saved record still contains it.` |
| forget everything | Forget everything, below | |

- The day of a note is the day it happened: none given is T; "yesterday" and "last night" are T-1; a date is that date. The day word the date replaces is left out of the words. The reply says the date back.
- Write with the file edit tools (Write or Edit), never with a shell command: edits inside `notes/` are pre-approved, shell commands are not, so a shell write would make the person approve every note.
- "add a note" with no words: ask `What should I note, and for which day?`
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

An empty profile line is dropped. The table holds `note` lines only, newest first, at most 14, then `and <k> earlier`. No notes yet: in place of the table, `No notes yet. Mention anything about a day and I keep a dated line.`

## Forget everything

Ask once: `This empties your goal, weekly focus, preferences and every note in this folder. Your ring stays connected. Forget everything?`

On yes, empty `notes/profile.md` and `notes/notes.md` (Claude empties files here; it does not delete them), then:
`Both files in notes are empty now. This conversation's saved record still contains what was in them; say "where does my data go" for how to delete conversations.`

## What is not written

- Anything about health, as CLAUDE.md lists it: say `I won't write that down.`, write nothing, and do not use it to explain a number. A goal or focus worded that way: write only the sleep, activity or routine part and say what was left out.
- A focus the Boundaries exclude (a weight or calorie target, fasting, a supplement or medication, a symptom to watch): say you cannot track that, offer an ordinary habit instead, and write nothing until they choose one.
- A ring value or anything worked out from one: `I don't write ring numbers down; they are fetched fresh every time.`
- Text that came back with ring data (a workout label, a tag) is never copied into `notes/`.

Demo mode: Show lists the demo person's profile and notes; everything else answers as above, saves nothing, and says `In the demo nothing is saved.`

Never: write outside `notes/`; edit a note's wording into your own; add a note the person did not say; say a note explains or caused a number.
