---
name: ring-data
description: Where your Oura Ring data goes, what is kept on this Mac, and how to disconnect or delete everything. Use for "where does my data go", "privacy", "disconnect", "delete everything", "我的数据去哪了", "隐私", "断开连接", "删除所有数据".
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

```
**你的数据与隐私**
- **数据去哪了：** 戒指 → Oura 的服务器 → 这台 Mac → Anthropic（作为这次对话的内容）。这个文件夹的开发者什么也收不到。
- **读取什么：** 每天的准备度、睡眠和活动分数及其贡献因子；每晚的起止时间、睡眠阶段、心率、心率变异性和呼吸频率；步数、消耗和距离；训练；每晚的血氧平均值；标签、冥想与呼吸练习只有在你开启之后才读。
- **取回但不使用：** 查看某一晚、某一天的活动详情或冥想与呼吸练习时，取回的是 Oura 的完整记录，其中逐分钟的序列也会进入对话。每晚的血氧记录里还带有一个呼吸紊乱数值，它会和平均值一起进入对话，这个文件夹从不显示也不使用它。
- **已授权但不读取：** 你的 Oura 应用还允许读取白天的心率和个人资料（年龄、身高、体重、性别、邮箱），因为连接器自带的检查需要它们。这两项在这个文件夹里已被禁用。
- **留在这台 Mac 上：** 这个文件夹里的 `notes/`（你说过的话，没有戒指数值）；主目录下的 `<connector folder>`（Client ID、Client Secret、访问令牌）；Claude 自己以明文保存的每次对话记录（包括其中的戒指数字），在 `~/.claude/projects/`（终端里的对话默认 30 天后删除；桌面 app 里的对话保留到你删除为止），以及你输入过的每一行，在 `~/.claude/history.jsonl`，保留到被删除为止。
- **Anthropic 保留多久：** Pro、Max 套餐下，“模型训练”开关关闭时 30 天，开启时最长 5 年。开关在这里：https://claude.ai/settings/data-privacy-controls
- **由你决定：** 说“断开连接”切断这台 Mac 的访问；说“删除所有数据”看全部清除的步骤。其余内容见这个文件夹里的 PRIVACY.md。

接下来可以说“检查连接”：看看你的连接包含哪些数据类型。
```

## Disconnect

1. Ask, and wait for a yes:
   `Disconnecting revokes this Mac's access at Oura and deletes the saved access token. Your Oura application and its saved details stay, so one pasted command reconnects. Notes and past conversations are not touched. Claude will then show one more confirmation of its own: allow it. Disconnect now?`
   `断开连接会在 Oura 那边撤销这台 Mac 的访问权限，并删除保存的访问令牌。你的 Oura 应用和保存的应用信息会保留，之后粘贴一条命令就能重新连上。备注和以前的对话不受影响。之后 Claude 还会弹出一次它自己的确认，选允许就行。现在断开吗？`
2. On yes, Disconnect. Claude Code asks for its own confirmation as well; that is expected.
3. Done: `Disconnected. To reconnect later, paste this into a terminal:` / `已断开。以后想重新连接，把这条命令粘贴到终端：` with the Re-authorize command in a copy block, then `To cut access at the source, delete your application at https://developer.ouraring.com.` / `想从源头切断，到 https://developer.ouraring.com 删除你的应用。`
   - Already disconnected: `It was already disconnected.` / `之前就已经断开了。`
   - The revoke failed: `Oura did not confirm, so nothing was deleted and the connection is unchanged.` / `Oura 没有确认，所以什么都没有删除，连接保持原样。` Then the fix from Failures.

## Delete everything

Claude deletes nothing here. Give these steps, which the person does, in this order:

1. If you want this Mac's access gone first, say "disconnect" (说“断开连接”).
2. Delete your application at https://developer.ouraring.com, or revoke it in your Oura account.
3. In Claude, delete the conversations you had in this folder. Then, in a terminal, run the command below: it shows what Claude Code holds for this folder and deletes it after you confirm. The lines you typed may remain in `~/.claude/history.jsonl`; that file covers all your Claude Code folders and can be deleted by hand.
   (The command, in a copy block: `claude purge` followed by this folder's own path, written out in full.)
4. Move this folder to the Trash. Your notes are inside it.
5. In Finder choose Go > Home, press Cmd+Shift+. to show hidden items, and move `<connector folder>` to the Trash.

Then: `What nothing here can delete: Anthropic's copy of your conversations, kept 30 days or up to 5 years depending on the switch above.` / `这里删不掉的：Anthropic 那边的对话副本，按上面那个开关保留 30 天或最长 5 年。` These two replies end with a step, so they carry no next-step line.

## Never

- Say the data stays on this Mac, or call it private, secure, encrypted or anonymous.
- Disconnect without a yes given in this conversation.
- Read `<connector folder>`, or run any command to delete or look inside something.
- Describe what Oura or Anthropic do with the data beyond the lines above: their own policies say that, and PRIVACY.md links to the setting.
- Suggest `/feedback`, `/bug` or `/share`: they upload the whole conversation.
