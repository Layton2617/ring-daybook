# connect

One-time setup, safe to run again: every step first checks whether it is already done and skips if so. One step per message; wait for the person ("next", "done", "好了") before the next one. Every message that waits ends with the reply to give: `Say "next" when that is done.` / `做完后说“好了”。` Do not number the steps for the person: the README numbers its steps differently. Commands are the ones in the Commands table of `.claude/rules/data-source.md`, referred to here by their Purpose name; errors are looked up in its Failures table. Before a command you run yourself, say in one sentence what it does; the README lists them all.

## 1. Say what is about to happen

Skip if `notes/profile.md` exists, or they agreed earlier: in this conversation, or they say they already did, or they came back with "continue". Otherwise say these four sentences, then ask whether to continue.

> 1. Connecting takes about 15 minutes: you create your own developer application on Oura's site (a Gen3 or later ring needs an active Oura Membership), paste one command into a terminal, and click Allow in your browser.
> 2. After that, each review fetches your ring data from Oura's servers to this Mac and sends it to Anthropic as part of this conversation; conversations are saved on this Mac as plain text, and the developer of this folder receives nothing.
> 3. The data is fetched by an unofficial community connector, not made by Oura; Oura's API agreement (June 2026) restricts using API data with AI models and points to Oura's own connection for AI tools (an "MCP server"), which ordinary developer applications cannot use yet.
> 4. You accept that agreement in your own name and Oura may disable your application; this tool will switch to the official route when it opens.

> 1. 连接大约需要 15 分钟：你在 Oura 的开发者网站上创建一个属于自己的应用（Gen3 及之后的戒指需要有效的 Oura 会员），在终端里粘贴一条命令，再在浏览器里点“允许”。
> 2. 之后每次回顾，戒指数据会从 Oura 的服务器取到这台 Mac，再作为对话内容发送给 Anthropic；对话以明文保存在这台 Mac 上，这个文件夹的开发者什么也收不到。
> 3. 取数据用的是一个非官方的社区连接器，不是 Oura 出品；Oura 的 API 协议（2026 年 6 月）限制把 API 数据用于 AI 模型，并指引这类用途改用 Oura 自己为 AI 工具提供的接入方式（“MCP server”），而普通开发者应用目前还用不了它。
> 4. 这份协议由你本人以自己的名义接受，Oura 有可能停用你的应用；官方通道开放后，本工具会切换过去。

## 2. Node.js

Run Node version. Fine: go on. Missing or too old: give these steps and stop.

1. Open https://nodejs.org and download the macOS Installer (.pkg) of the LTS version.
2. Double-click the downloaded file and click through the installer. It asks for the Mac password; that is the installer, and it is normal.
3. Quit Claude completely (Cmd+Q), open this folder again and say "continue" / “继续”.

## 3. Is it already connected?

Run Check (the first run downloads the connector and can take a minute). Read it as data-source.md says:

- connected: go to step 7;
- application details saved but not connected (no usable token, or a scope missing): go to step 5, and in step 6 use Re-authorize instead of Connect;
- otherwise: step 4.

## 4. The Oura application

Ask them to open https://developer.ouraring.com, sign in with the account their phone app uses, and start a new application. Then go through the form one field per message: what the field is, the value in a copy block, wait for "next". Name each field by the label on their page, in English, also when replying in Chinese. If a label on their page differs, ask what they see; do not guess.

| Field | Value | Say with it |
|---|---|---|
| Name | `My Daybook` | any name works as long as it does not contain "Oura" |
| Description | `Personal single-user tool that reads my own ring data on my own computer.` | |
| Contact email | their own, typed by them | do not ask them to tell you |
| Website | `https://github.com/Layton2617/ring-daybook` | |
| Privacy policy | `https://github.com/Layton2617/ring-daybook/blob/main/PRIVACY.md` | |
| Terms of service | `https://github.com/Layton2617/ring-daybook/blob/main/TERMS.md` | |
| Redirect URI | `http://localhost:3000/callback` | exact: http not https, no slash at the end |
| Scopes | daily, heartrate, personal, workout, spo2 | tick these five: the connector asks for them and reports a problem if one is missing. This folder reads what daily, workout and spo2 give. heartrate and personal are ticked only because the connector's own check expects them; daytime heart rate and personal details are not read here. Any other box stays as it is. If the boxes on their page are named differently, ask what they see. |

Then: accepting Oura's API agreement is theirs to do; you cannot do it for them. They save, and keep the page that shows the Client ID and Client Secret open. The secret goes only into the terminal in step 6, never into this chat. If they paste it here anyway, do not repeat it, and suggest making a new secret on that page if it offers one.

## 5. Port

Run the port check. Free: go on. In use: name the program and ask them to quit it, then check again.

## 6. The terminal command

1. They open a terminal: in the desktop app, the built-in terminal pane (press Control and the backtick key, the one above Tab); otherwise the macOS Terminal app (Cmd+Space, type Terminal, Return).
2. Give the Connect command in a copy block. Before they paste it, tell them what they will see, as data-source.md describes it: the client id prompt, then the client secret prompt and how it looks (that look is normal), then the browser.
3. In the browser they leave every box ticked and click Allow. The page that follows may show the connector author's project name; that is expected.
4. They come back and say "done".

If the browser did not open, the "browser did not open" command prints a link to open by hand. Any error: Failures.

## 7. Verify

Connection, then Readiness for T-2..T (T from Today's date).

- Ring tools not in this session: ask them to start a new session in this folder and say "continue" / “继续”; step 3 will bring them back here.
- Error: Failures. A 403 is most often the Membership.
- Zero sleep and readiness records on a new ring is normal. Do step 8, skip step 9, and ask them to wear the ring tonight, open the Oura app tomorrow morning and say "good morning" / “早安”. Then steps 10 and 11.

## 8. Profile

Skip if `notes/profile.md` exists and is not empty. Otherwise ask these four in one message, and say with the last one: please leave out medical history and medication, I do not write those down.

1. Which language should I reply in, and what should I call you?
2. What do you want from this? In your own words.
3. When do you usually go to bed and get up?
4. Anything I should keep in mind?

Write `notes/profile.md` in the format in CLAUDE.md, `since` = today. If Claude asks them to allow creating the file, they allow it.

## 9. First review

Run the morning review (`ring-morning`).

## 10. Day to day

Steps 10 and 11 are one message, sent after their reply to the first review, in place of that review's next-step line. Tell them, briefly:

- each morning, once the phone app has synced: "good morning" / “早安”;
- once a week: "weekly review" / “周回顾”;
- mention anything worth remembering about a day (travel, a late night, hard training) and it goes into `notes/`, a folder they can open and edit;
- if something stops working: "check connection" / “检查连接”. About once a month the connection may need renewing; you will give them one command to paste.

## 11. The menu

Show the menu exactly as `ring-menu` prints it, then this one line, and stop:

> Tags and meditation and breathing sessions (15 and 16) are an optional extra. They are off for now and may not be available for your Oura application; either item gives you the steps.

> 标签、冥想与呼吸练习（第 15、16 项）是可选的额外功能，现在没有开启，你的 Oura 应用也不一定能用；说其中任何一项，我会把开启步骤给你。
