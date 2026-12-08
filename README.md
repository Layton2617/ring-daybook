# ring-daybook: Oura Ring reviews in Claude Code (unofficial)

A folder you open in Claude Code to look at your own Oura Ring data: a short morning review, weekly and monthly reviews, a plan for the day, and plain answers about sleep, readiness, activity, workouts, heart rate and HRV during sleep, and blood oxygen, each next to your own recent numbers, with at most one small habit suggestion. It comes as 20 ready-made Claude skills and reads your data through a community MCP server. It is a general wellness tool. It is not a medical device, it does not diagnose or interpret symptoms, and it is not made by, affiliated with or endorsed by Oura. It is free, runs on macOS, and you set it up yourself.

**What to say: [PROMPTS.md](PROMPTS.md).** Ready-to-copy phrases for everything it can do, so you never have to think about what to ask. Or just say `menu` and answer with a number.

## What a morning review looks like

Every number below is made up.

> **Morning review · Tue 8 Dec**
>
> Ring estimates beside your baseline: the median of the previous 14 days (lowest–highest).
>
> **Sleep · last night** · baseline 24 Nov–7 Dec, 14 nights
> - Sleep score 74 · baseline 81 (68–88)
> - Total sleep 6h 21m · baseline 7h 05m (5h 48m–7h 52m)
> - Bedtime 23:52 → wake 07:05
> - Sleep efficiency 88% · baseline 90% (84–94)
> - Average HRV 41 ms · baseline 46 (33–58, 13 nights)
> - Lowest heart rate 54 bpm · baseline 52 (49–57, 13 nights)
>
> **Readiness · today** · 14 days
> - Readiness 72 · baseline 80 (66–89)
> - Lowest two contributors (Oura's 1–100 scores, not measurements): previous night 61, sleep balance 68
>
> **Activity · yesterday** · baseline 23 Nov–6 Dec, 14 days
> - Activity score 86 · baseline 79 (61–93)
> - Steps 9,420 · baseline 7,900 (3,150–12,480)
> - Active calories 410 kcal · baseline 365 (180–620)
>
> **One thing for today:** you want a steadier bedtime, and last night started about 40 minutes later than your usual 23:15. One option: lights out by 23:15 tonight.
>
> Anything from yesterday or last night worth noting?

## What you need

- A Mac.
- Claude on a paid plan (Pro or above): the Claude desktop app, or the `claude` command in a terminal.
- An Oura Ring that has synced with the Oura app on your phone. Gen3 and later rings need an active Oura Membership; without it Oura refuses to hand over the data.
- About 15 minutes.

Not usable in mainland China, because Claude is not available there.

## Where your data goes

Ring → Oura's servers → your Mac → Anthropic.

1. Your ring syncs to Oura's servers through the phone app, as it already does.
2. A small connector program on your Mac fetches your records from Oura, using an Oura application that you create and only you use. In this folder Claude is instructed to read only your daily scores, your sleep (including time in each sleep stage, breathing rate, and heart rate and HRV during sleep), your activity, your workouts and the nightly blood oxygen average; and, only if you turn that optional extra on, your tags and your meditation and breathing sessions.
3. What Claude reads becomes part of your conversation. It is sent to Anthropic, the company that makes Claude, to produce the reply, and is handled under your own Claude account's settings. Some records arrive with minute-by-minute series that the reviews do not use; those reach the conversation all the same.
4. Claude keeps your conversations on your Mac in plain text (not encrypted), including the ring numbers that appeared in them.
5. This folder keeps two small note files in `notes/`: your preferences and things you told Claude. Words only, no ring numbers.
6. The developer of this folder receives nothing. There is no server, no account and no analytics on this project's side.

So your data does not stay on your computer: it goes to Anthropic as conversation content. Details are in [PRIVACY.md](PRIVACY.md).

## Before you connect: Oura's API agreement

To connect, you create your own Oura developer application and accept Oura's API agreement in your own name. Know this first:

- This tool reads your data through an unofficial connector made by the community, not by Oura.
- Oura's API agreement (June 2026) restricts using API data with AI models and points to a server that Oura runs for AI assistants instead. Ordinary developer applications cannot use that server yet.
- Oura may therefore disable your application. If it does, the reviews stop working.
- When Oura's official route opens to ordinary applications, this tool will switch to it.

If you are not comfortable with that, stop at the demo (step 3).

## Install

These steps are for the Claude desktop app. The terminal version follows.

1. **Download.** Get the ZIP from <https://github.com/Layton2617/ring-daybook/archive/refs/heads/main.zip> and unzip it (double-click it if your browser has not already done so). You get a folder named `ring-daybook-main`. Move it into your home folder (in Finder: Go > Home), not Documents or Desktop, which may sync to iCloud. Do not rename or move it later: Claude remembers your approvals by the folder's location.
2. **Open it in Claude.** Open the Claude app, go to the **Code** tab and choose `ring-daybook-main` as the folder to work in. If Claude asks whether you trust this folder, choose to trust it: that lets the folder's instructions apply, and lets Claude read your ring's records, run the four checks listed below and keep its notes in `notes/` without asking each time. If Claude asks whether to enable a server called `ring`, allow it. That is the connector. If Node.js is not installed yet, `ring` cannot start and Claude may show a warning about it; that is expected until step 4. If Node.js is already installed, allowing `ring` downloads the connector now; it contacts Oura only after you connect.
3. **Try it.** Type `try it`. Claude runs a morning review on made-up data, and from then on every item on the menu works on the same made-up data until you say `connect` or `stop the demo`. This needs nothing from the later steps.
4. **Say `connect`.** Claude tells you what will happen and asks whether to continue. It then checks for Node.js, a free program the connector runs on. If it is missing, Claude gives you the steps: download the macOS installer (LTS) from nodejs.org, install it (the installer asks for your Mac password; that is the installer, not Claude), quit Claude completely (Cmd+Q), open this folder again and say `continue`. If Claude asks permission to run one of the commands listed below, allow it.
5. **Create your Oura application.** Claude sends you to <https://developer.ouraring.com>; sign in with the Oura account your ring uses. Claude gives you the value for each field, one at a time, to copy in. Under scopes, tick five: daily, heartrate, personal, workout, spo2. If the labels on your page differ, tell Claude what you see. (heartrate and personal are ticked only because the connector's own check expects them; this folder does not read your daytime heart rate or your personal details such as age, height and weight.) This is where you accept Oura's API agreement. After saving, the page shows a Client ID and a Client Secret. Leave the page open, and never paste the secret into the chat.
6. **Paste one command.** Open the terminal built into the Claude app (press Control and the backtick key, the one above Tab), or the Terminal app on your Mac (Cmd+Space, type Terminal, press Return). Paste the command Claude gives you and press Return. Paste the Client ID when asked, then the Client Secret. The secret is hidden as you enter it; you may see only `*` characters and no label. That is normal. Your browser opens Oura's permission page: leave every box ticked and allow. The page that confirms the connection may show the name of the connector author's project; that is normal too. Go back to Claude and say `done`.

Claude then checks the connection, asks four short questions (reply language, what you want from this, your usual bed and wake times, anything to keep in mind) and gives your first morning review, followed by the menu of everything else you can ask for. If Claude asks before it creates or changes a file in `notes/`, allow it. Do not share medical history or medication in your answers. With a new ring that has not been worn overnight there is no sleep data yet; come back tomorrow morning.

**Terminal version.** Only two steps differ:

- Step 2: open the Terminal app, type `cd ~/ring-daybook-main` and press Return, then type `claude` and press Return. Trust the folder and approve the `ring` server when asked.
- Step 6: open a second Terminal window (Cmd+N) and paste the command there.

**Recommended, before step 4.** Turn off the use of your chats for model training at <https://claude.ai/settings/data-privacy-controls>. This also shortens how long Anthropic keeps your conversations, from up to 5 years to 30 days.

**Optional, any time after connecting: tags and sessions.** The tags you enter in the Oura app, and its meditation and breathing sessions, are off by default and may not be available for your Oura application. Say `my tags` or `meditation sessions` and Claude gives you the steps: tick `tag` and `session` on your Oura application, paste one longer command (the last row of the table below) into a terminal, and allow in the browser. If the browser shows Oura's own "Something went wrong" page instead, press Control+C in the terminal and run the plain renew command (the row above it): nothing is lost and everything else keeps working. Once they are on, every later renewal must use the longer command, or tags and sessions are switched off again.

## Daily use

Open the Oura app on your phone first so last night has synced. Then open this folder in Claude, start a new session (**+ New** in the sidebar) and say `good morning`.

For everything else say `menu`: Claude lists twenty numbered items, and you answer with a number or with the words beside it. [PROMPTS.md](PROMPTS.md) has ready-to-copy phrases for every item, and ready sequences for common situations (every morning, Sunday evening, after a trip, a bad night). Read it on GitHub, where every phrase has a copy button: <https://github.com/Layton2617/ring-daybook/blob/main/PROMPTS.md>.

| Say | You get |
|---|---|
| `menu` | Everything it can do, numbered |
| `good morning` | The morning review |
| `plan my day` | Go for it, keep it steady or take it easy; and when to wind down tonight |
| `weekly review` | The last 7 complete days against the 7 before, your workouts, and one focus for the coming week |
| `monthly review` | The last 30 complete days against the 30 before |
| `sleep details` | Last night in full: sleep stages, time to fall asleep, heart rate, naps |
| `check connection` | A short status block that is safe to paste into a GitHub issue |
| `try it` | The demo on made-up data |
| `connect my ring` | Setup, or repair of a broken connection |

You can write in another language too, and Claude replies in it. Typing `/` and then `ring` lists the same items as commands. Entries in that list marked (MCP) come from the connector, not from this folder: ignore them.

If you mention something worth remembering (travel, a late dinner, a hard training day), Claude keeps a dated one-line note in `notes/` and puts it beside that day in the weekly and monthly reviews. It does not write down anything about your health conditions, medication or symptoms.

## Every command that runs on your Mac

| Command | Who runs it | What it does |
|---|---|---|
| `node --version` | Claude | Checks that Node.js 20 or newer is installed |
| `date +%F` | Claude | Reads today's date |
| `npx -y oura-mcp-unofficial@<version> doctor --json` | Claude | Checks the connector and the saved connection. Local only, prints no secrets. Downloads the connector if it is not there yet |
| `lsof -nP -iTCP:3000 -sTCP:LISTEN` | Claude | Checks that nothing else is using port 3000, which the connection step needs for a moment |
| `npx -y oura-mcp-unofficial@<version> setup --client generic --redirect-uri http://localhost:3000/callback --privacy-mode summary` | You, in a terminal | Saves your Client ID and Secret on your Mac and opens Oura's permission page |
| `npx -y oura-mcp-unofficial@<version> auth` | You, in a terminal | Renews the connection when it has expired: opens Oura's permission page again. With `--no-open` added if the browser does not open by itself |
| `OURA_SCOPES=daily,heartrate,personal,workout,spo2,tag,session npx -y oura-mcp-unofficial@<version> auth` | You, in a terminal, and only if you turn on tags and sessions | The same permission page, also asking Oura for the two optional permissions, tag and session. Oura may refuse it; see Troubleshooting. `--no-open` works here too |

`<version>` stands for the fixed version number written in `.mcp.json`. Claude always gives you the full line to copy. The four commands Claude runs are approved in advance in `.claude/settings.json`. Claude Code also lets read-only commands such as `ls`, `cat`, `grep` and `find` run without asking. Any other command asks you first, unless you have switched Claude to a different permission mode yourself. Claude also starts the connector itself each time you open this folder, as declared in `.mcp.json`.

Never:

- No `sudo`, and Claude never asks for your Mac password.
- Claude never reads `~/.oura-mcp`, where the connector keeps your Client Secret and tokens, and never asks you to type the secret into the chat.
- Nothing outside this folder, apart from the commands above. If Claude asks to do something else outside this folder, say no.
- Claude never disconnects your ring from Oura unless you ask, and it asks you to confirm first.

## Third-party code

The connector is `oura-mcp-unofficial`, a community package that is not made or endorsed by Oura or by this project. It is downloaded from npm (the public registry for Node.js programs) the first time Claude starts it, runs with your own user permissions, and holds your Client Secret and access tokens in `~/.oura-mcp`. This folder pins one fixed version of it.

## What it cannot do

- No heart rate during the day or during a workout. The connector cannot read a day of it. Heart rate and HRV during sleep are available instead.
- No stress, resilience, VO2 max, cardiovascular age, Oura's bedtime recommendation, rest mode or ring battery. The connector does not provide them.
- Blood oxygen is the nightly average only, and needs a Gen3 or later ring with Blood Oxygen Sensing switched on in the Oura app.
- Tags and sessions are an optional extra that may not be available for your Oura application, and tags made in the current Oura app may not appear.
- Sleep stages, breathing rate and the split of a day's activity are shown for one night or one day at a time, without a baseline or a trend.
- No automatic morning run. You ask each time.
- No medical interpretation. It will not name conditions, read symptoms or lab results, advise on medication or supplements, or tell you that you are fine. Blood oxygen, temperature deviation, breathing rate, heart rate and HRV are given as numbers beside your own baseline, and nothing more. Ring values are estimates from a consumer device.
- macOS only.

[PROMPTS.md](PROMPTS.md) lists what to ask instead.

## Troubleshooting

At any time you can say `check connection` and Claude will find where it is stuck.

| What you see | What to do |
|---|---|
| Claude says Node.js is missing or older than 20 | Install the LTS version from nodejs.org (macOS installer), quit Claude completely (Cmd+Q), open this folder again, say `continue` |
| Claude says port 3000 is in use | Quit the program Claude names, then say `continue` |
| `invalid_client` in the terminal | A character of the secret was lost when pasting. Paste the connect command again |
| A redirect URI error on Oura's page | In your Oura application, compare the Redirect URI character by character with `http://localhost:3000/callback` |
| The terminal says it timed out waiting | You have 5 minutes to allow. Say `check connection` and paste the renew command it gives into a terminal; no secret needed |
| It worked before and now says expired, 401 or not authorized | Same: say `check connection` and paste the renew command it gives. This can happen about once a month. If you turned on tags and sessions, Claude gives you the longer command |
| After the longer command for tags and sessions, the browser shows Oura's "Something went wrong" page and the terminal keeps waiting | Oura refused the two optional permissions; they may not be available for your Oura application. Press Control+C in the terminal, say `check connection` and run the renew command it gives. Nothing is lost, and everything except tags and sessions keeps working |
| Claude says tags or sessions are not turned on | They are an optional extra. Say yes when Claude offers the steps, or leave them off |
| 403 | Your Oura Membership is not active (Gen3 and later need it), or a box was unticked on Oura's permission page. For the second, renew and leave every box ticked |
| 429 | Oura is limiting requests. Wait a few minutes |
| Claude says it cannot see the ring tools | Start a new session in this folder (**+ New** in the sidebar, same folder), allow `ring` if asked, then say `continue`. In the terminal, `claude mcp list` shows whether it is approved and `claude mcp reset-project-choices` lets you approve again |
| Activity shows but no sleep or readiness | New ring, or the phone app has not synced. Wear it overnight, open the Oura app, come back tomorrow morning |
| No blood oxygen, or a night without a value | A ring older than Gen3, the Blood Oxygen Sensing switch off in the Oura phone app's settings, or a sleep shorter than three hours |

## Updating

There is no updater. To update:

1. Download the new ZIP and unzip it.
2. Open the old folder's `notes` folder and copy `profile.md` and `notes.md` into the new folder's `notes` folder.
3. Move the old folder to the Trash, then put the new one in the same place under the same name.

Do not let Finder "Replace" the old folder with the new one: that deletes your notes. You do not need to connect again; the connection is stored outside the folder. Claude may ask once more whether to trust the folder or enable `ring`.

## Removing everything

To only cut the connection and keep the folder, say `disconnect`: Claude asks you to confirm (once in the chat, once in its own permission prompt), then revokes the access at Oura and deletes the access token on this Mac. To remove everything:

1. To cut this Mac's access first, say `disconnect`.
2. Delete your application at <https://developer.ouraring.com>, or revoke its access in your Oura account.
3. In Claude, delete the conversations you had in this folder. Then, in a terminal, `claude purge ~/ring-daybook-main` shows what Claude Code holds for this folder and deletes it after you confirm.
4. Move this folder to the Trash. Your notes are inside it.
5. Delete the hidden folder `~/.oura-mcp`: in Finder choose Go > Home, press Cmd+Shift+. to show hidden items, and move `.oura-mcp` to the Trash.

What this tool cannot delete for you: Claude Code keeps its own plain-text records on your Mac under `~/.claude`, including conversation transcripts in `~/.claude/projects/` and the lines you typed in `~/.claude/history.jsonl`. Transcripts of terminal sessions are deleted after 30 days by default; those of desktop app sessions stay until you delete them. Step 3 removes the transcripts; it may leave the typed lines in `history.jsonl`, a file that covers all your Claude Code folders and that you can delete by hand. Anthropic keeps its copy of your conversations for 30 days or up to 5 years, depending on the setting above. The connector's program code stays in npm's cache (`~/.npm`); it contains none of your data.

## Getting help

Open an issue at <https://github.com/Layton2617/ring-daybook/issues>. Say `check connection` first and paste the status block; it contains no secrets and no ring values.

- Never paste health data, screenshots of your data, tokens or the Client Secret.
- Do not use `/feedback`, `/bug` or `/share` in a ring conversation: they upload the whole conversation.
- If Claude asks "Can Anthropic look at your session transcript?", answer No in a ring conversation: Yes uploads the whole conversation.

MIT licence. See [TERMS.md](TERMS.md).
