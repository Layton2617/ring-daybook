---
name: ring-data
description: Where your Oura Ring data goes, what is kept on this Mac, and how to disconnect or delete everything. Use for "where does my data go", "privacy", "disconnect", "delete everything".
argument-hint: "[disconnect | delete everything]"
---

# /ring-data

Asked for: `$ARGUMENTS`. If empty, take it from what the person said; with nothing more specific, the Overview. A narrower question ("what is stored on this Mac", "where is the model-training switch") gets only its own lines of the Overview.

Always about the person's real setup, demo mode or not, so the reply carries no demo line. Reads no ring data and works before a profile exists. `<connector folder>` and the commands are the ones `.claude/rules/data-source.md` names.

## Overview

```
**Your data and privacy**
- **Where it goes:** ring → Oura's servers → this Mac → Anthropic, as part of this conversation. The developer of this folder receives nothing.
- **What is read:** daily readiness, sleep and activity scores with their contributors; each night's times, sleep stages, heart rate, HRV and breathing rate; steps, calories and distance; workouts; the nightly blood oxygen average; tags and sessions only once you turn them on.
- **Fetched but not used:** the detail items for one night, one activity day and sessions bring Oura's full record, so its minute-by-minute series reach the conversation as well. The nightly blood oxygen record also carries a breathing-disturbance figure; it arrives with the average, and this folder never shows or uses it.
- **Granted but not read:** your Oura application also allows daytime heart rate and personal details (age, height, weight, sex, email), because the connector's own check expects them. Both are blocked in this folder.
- **Kept on this Mac:** `notes/` in this folder (your words, no ring values); `<connector folder>` in your home folder (Client ID, Client Secret, access tokens); Claude's own plain-text record of each conversation, ring numbers included, under `~/.claude/projects/` (terminal conversations are deleted after 30 days by default; Desktop-app conversations are kept until you delete them), and the lines you typed in `~/.claude/history.jsonl`, kept until deleted.
- **Kept by Anthropic:** on Pro and Max plans, 30 days when the model-training switch is off, up to 5 years when it is on. The switch: https://claude.ai/settings/data-privacy-controls
- **Yours to decide:** "disconnect" cuts this Mac's access; "delete everything" gives the steps to remove it all. PRIVACY.md in this folder has the rest.

Next: say "check connection" to see which data types your connection includes.
```

## Disconnect

1. Ask, and wait for a yes:
   `Disconnecting revokes this Mac's access at Oura and deletes the saved access token. Your Oura application and its saved details stay, so one pasted command reconnects. Notes and past conversations are not touched. Claude will then show one more confirmation of its own: allow it. Disconnect now?`
2. On yes, Disconnect. Claude Code asks for its own confirmation as well; that is expected.
3. Done: `Disconnected. To reconnect later, paste this into a terminal:` with the Re-authorize command in a copy block, then `To cut access at the source, delete your application at https://developer.ouraring.com.`
   - Already disconnected: `It was already disconnected.`
   - The revoke failed: `Oura did not confirm, so nothing was deleted and the connection is unchanged.` Then the fix from Failures.

## Delete everything

Claude deletes nothing here. Give these steps, which the person does, in this order:

1. If you want this Mac's access gone first, say "disconnect".
2. Delete your application at https://developer.ouraring.com, or revoke it in your Oura account.
3. In Claude, delete the conversations you had in this folder. Then, in a terminal, run the command below: it shows what Claude Code holds for this folder and deletes it after you confirm. The lines you typed may remain in `~/.claude/history.jsonl`; that file covers all your Claude Code folders and can be deleted by hand.
   (The command, in a copy block: `claude purge` followed by this folder's own path, written out in full.)
4. Move this folder to the Trash. Your notes are inside it.
5. In Finder choose Go > Home, press Cmd+Shift+. to show hidden items, and move `<connector folder>` to the Trash.

Then: `What nothing here can delete: Anthropic's copy of your conversations, kept 30 days or up to 5 years depending on the switch above.` These two replies end with a step, so they carry no next-step line.

## Never

- Say the data stays on this Mac, or call it private, secure, encrypted or anonymous.
- Disconnect without a yes given in this conversation.
- Read `<connector folder>`, or run any command to delete or look inside something.
- Describe what Oura or Anthropic do with the data beyond the lines above: their own policies say that, and PRIVACY.md links to the setting.
- Suggest `/feedback`, `/bug` or `/share`: they upload the whole conversation.
