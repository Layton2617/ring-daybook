# Privacy

This page covers ring-daybook and any personal Oura application set up by following it. Each such application has one user: the person who created it, reading their own ring data on their own Mac. The developer of ring-daybook runs no server and receives no data from anyone.

Your data does not stay on your computer. It travels from Oura's servers to your Mac, and from there to Anthropic as part of your conversation with Claude.

## Who handles what

| Who | What |
|---|---|
| Oura | Your ring data, as before. Your Oura application lets a program on your Mac fetch it. Oura's own privacy policy applies. |
| The connector, on your Mac | `oura-mcp-unofficial`, a community package from npm, not made or endorsed by Oura or by this project. It fetches your records from Oura and hands them to Claude. It keeps your Client ID, Client Secret and access tokens in `~/.oura-mcp`. From our reading of the pinned version's source, it contacts only Oura's servers and keeps no copy of your records on disk. That is a reading of one version, not a guarantee. |
| Anthropic | Whatever Claude reads from the ring, and whatever you type, is conversation content. It is sent to Anthropic to produce the reply, under your own Claude account and Anthropic's terms and privacy policy. |
| Claude Code, on your Mac | Keeps a plain-text (not encrypted) transcript of each conversation, including the ring numbers in it, under `~/.claude/projects/`, and the lines you typed in `~/.claude/history.jsonl`. |
| The developer of ring-daybook | Nothing. |

## What is read

In this folder Claude is instructed to read only:

- daily readiness, sleep and activity scores with their contributors, and a temperature deviation value (returned with readiness; shown as a number only, in the readiness detail or when you ask for it);
- for each night: bedtime, wake time, total sleep, efficiency, average HRV, lowest heart rate;
- for one night at a time, when you ask for sleep in detail: time in deep, REM and light sleep and awake, time to fall asleep, time in bed, average breathing rate, average heart rate, and naps;
- daily steps, calories and walking distance; and for one day at a time, when you ask for activity in detail: how the day's time was split between activity levels, sitting, resting and not wearing the ring, inactivity alerts, and Oura's daily targets;
- workouts: type, intensity, calories, distance, start and end time, source, and the label you typed, if any;
- the nightly blood oxygen average;
- only if you turn on the optional extra: the tags you entered in the Oura app, with their text, and your meditation, breathing, relaxation, nap and rest sessions (type, start and end time, mood, and heart rate and HRV during the session).

More reaches the conversation than the reviews use. For one night in detail, one activity day in detail, sessions and blood oxygen, the connector hands Claude Oura's whole record. That includes series the reviews ignore: heart rate, HRV, movement and sleep stage through the night, activity level for every minute of the day, the readings during a session, and with blood oxygen a second figure, a breathing disturbance index. Claude is instructed never to print, summarise or compute from these series, and never to show or use that index. They are still part of the conversation: sent to Anthropic and saved in the transcript on your Mac like everything else.

Your Oura application is granted five scopes, the connector's defaults: daily, heartrate, personal, workout and spo2. Three are used: daily, workout and spo2. heartrate and personal are granted only because the connector's own check expects them; this folder does not read your daytime heart rate or your personal details (age, height, weight, sex, email), and the tools for both are blocked in this folder's settings (`.claude/settings.json`), together with every other connector tool that is not needed. Two more scopes, tag and session, are requested only if you turn on the optional extra, and Oura may not grant them.

Disconnecting is the one connector action Claude has to ask you about each time.

The connector also offers prompts of its own (the entries marked (MCP) in the "/" menu) and a few data pages, one of them with personal details. Claude is instructed never to use them, and the built-in tools that read such pages are denied in this folder's settings. The prompts cannot be blocked that way, so do not run the (MCP) entries yourself.

## How long it is kept

- **Anthropic.** On personal plans such as Pro and Max: 30 days if you have turned off the use of your chats for model training, up to 5 years if it is on. Change it at <https://claude.ai/settings/data-privacy-controls>.
- **Transcripts on your Mac.** Terminal sessions: deleted after 30 days by default. Desktop app sessions: kept until you delete them.
- **`/feedback`, `/bug`, `/share`.** These upload the whole conversation to Anthropic, which keeps it for 5 years. Do not use them in a ring conversation.
- **The "Can Anthropic look at your session transcript?" prompt.** Answering Yes uploads the whole conversation; Anthropic keeps it for up to 6 months. Answer No in a ring conversation.

## What is stored on your Mac, and how to delete it

| Where | What | To delete |
|---|---|---|
| `notes/` in this folder | Your preferences and dated one-line notes of things you said. No ring values; nothing about your health conditions, medication or symptoms; nothing copied from your tags or workout labels. | Delete the files, or the folder |
| `~/.oura-mcp` | Client ID, Client Secret, access tokens | Delete the folder |
| `~/.claude/projects/`, `~/.claude/history.jsonl` | Claude Code's transcripts and typed lines | Delete the conversations in Claude; in a terminal, `claude purge` followed by this folder's path removes the transcripts. The typed lines in `history.jsonl` may remain: that file covers all your Claude Code folders and can be deleted by hand |

This folder's settings turn off Claude's automatic memory, so that nothing about your health is saved outside `notes/` apart from the transcripts above.

To cut off access at the source, delete your application at <https://developer.ouraring.com> or revoke it in your Oura account. Saying `disconnect` to Claude does the revoking for you after you confirm, and deletes the access token on your Mac; your Client ID and Client Secret stay in `~/.oura-mcp` until you delete that folder.

## Analytics

This project adds no analytics or tracking of its own. The programs it relies on have theirs: Claude Code sends usage metrics and error reports to Anthropic, and GitHub and npm see the downloads.

## Contact

Open an issue at <https://github.com/Layton2617/ring-daybook/issues>. Do not include health data, screenshots of your data, tokens or the Client Secret.
