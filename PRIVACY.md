# Privacy

English first. [中文在后](#隐私说明).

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

---

# 隐私说明

本页适用于 ring-daybook，以及任何人照它的步骤创建的个人 Oura 应用。每个这样的应用只有一个用户：创建它的人，在自己的 Mac 上读取自己的戒指数据。ring-daybook 的开发者不运行任何服务器，也收不到任何人的数据。

你的数据并不是只留在自己的电脑上。它从 Oura 的服务器到你的 Mac，再作为你和 Claude 对话的一部分发送给 Anthropic。

## 谁处理什么

| 谁 | 处理什么 |
|---|---|
| Oura | 你的戒指数据，和以前一样。你创建的 Oura 应用允许你 Mac 上的程序取回这些数据。适用 Oura 自己的隐私政策。 |
| 你 Mac 上的连接器 | `oura-mcp-unofficial`，来自 npm 的社区软件包，不是 Oura 或本项目做的，也未获 Oura 认可。它从 Oura 取回你的记录并交给 Claude，把你的 Client ID、Client Secret 和访问令牌保存在 `~/.oura-mcp`。根据我们对所固定版本源代码的阅读，它只连接 Oura 的服务器，不在磁盘上留存你的记录。这只是对某一个版本的阅读结论，不是保证。 |
| Anthropic | Claude 从戒指读到的内容，以及你输入的内容，都属于对话内容，会发送给 Anthropic 来生成回复，受你自己的 Claude 账号以及 Anthropic 的条款和隐私政策约束。 |
| 你 Mac 上的 Claude Code | 在 `~/.claude/projects/` 下以明文（未加密）保存每次对话的记录，包括其中的戒指数字；在 `~/.claude/history.jsonl` 里保存你输入过的每一行。 |
| ring-daybook 的开发者 | 什么都没有。 |

## 读取哪些数据

在这个文件夹里，Claude 按说明只读取：

- 每天的准备度、睡眠分数和活动分数及各自的贡献因子，以及一个体温偏差值（随准备度一起返回；只给数字，在准备度详情里或你问到时才显示）；
- 每晚的上床时间、起床时间、总睡眠时长、睡眠效率、平均心率变异性、最低心率；
- 在你要看睡眠详情时，一次一晚：深睡、快速眼动睡眠、浅睡和清醒的时长，入睡时间，卧床时间，平均呼吸频率，平均心率，以及小睡；
- 每天的步数、卡路里和步行距离；在你要看活动详情时，一次一天：一天的时间在各强度活动、久坐、休息和未佩戴之间怎么分配，久坐提醒，以及 Oura 的每日目标；
- 训练：类型、强度、消耗、距离、起止时间、来源，以及你自己填的标注（如果有）；
- 每晚的血氧平均值；
- 只有在你开启可选功能之后：你在 Oura app 里打的标签及其文字，以及你的冥想、呼吸、放松、小睡和休息练习（类型、起止时间、心情，以及练习期间的心率和心率变异性）。

进入对话的内容比回顾实际用到的多。在读取某一晚的详情、某一天的活动详情、练习记录和血氧时，连接器交给 Claude 的是 Oura 的整条记录，其中包括回顾不使用的序列数据：整晚的心率、心率变异性、体动和睡眠阶段，一天里每分钟的活动强度，练习期间的读数；血氧记录里还带有第二个数值，即呼吸紊乱指数（breathing disturbance index）。Claude 按说明不会输出、概括或计算这些序列，也不会显示或使用那个指数。但它们仍然是对话的一部分：和其他内容一样会发送给 Anthropic，并保存在你 Mac 上的对话记录里。

你的 Oura 应用获得五个 scope，是连接器的默认值：daily、heartrate、personal、workout、spo2。实际用到的是三个：daily、workout、spo2。heartrate 和 personal 只是因为连接器自己的检查要求有它们才授予的；这个文件夹不读取你白天的心率，也不读取你的个人资料（年龄、身高、体重、性别、邮箱），对应的两个工具已在这个文件夹的设置（`.claude/settings.json`）里禁用，其他用不到的连接器工具也一并禁用。另外两个 scope，tag 和 session，只有在你开启可选功能时才会申请，而且 Oura 不一定会授予。

断开连接是唯一一个 Claude 每次都必须先问你的连接器操作。

连接器还自带几个提示词（“/” 菜单里标着 (MCP) 的条目）和几个数据页面，其中一个含有个人资料。Claude 按说明不会使用它们，读取这类页面的内置工具也已在这个文件夹的设置里禁用。提示词没法用这种方式屏蔽，所以请不要自己去运行那些 (MCP) 条目。

## 保留多久

- **Anthropic。** Pro、Max 等个人套餐：关闭“用对话训练模型”时保留 30 天，开启时最长 5 年。在 <https://claude.ai/settings/data-privacy-controls> 修改。
- **你 Mac 上的对话记录。** 终端会话：默认 30 天后删除。桌面 app 会话：保留到你删除为止。
- **`/feedback`、`/bug`、`/share`。** 它们会把整段对话上传给 Anthropic，并保留 5 年。不要在与戒指相关的对话里使用。
- **“Can Anthropic look at your session transcript?” 询问。** 选 Yes 会上传整段对话，Anthropic 最长保留 6 个月。在与戒指相关的对话里选 No。

## 你的 Mac 上存了什么，怎么删除

| 位置 | 内容 | 删除方法 |
|---|---|---|
| 这个文件夹里的 `notes/` | 你的偏好，以及带日期的一行行记录（你说过的话）。没有戒指数值，不记健康状况、用药和症状，也不会抄录你的标签或训练标注。 | 删除其中的文件，或整个文件夹 |
| `~/.oura-mcp` | Client ID、Client Secret、访问令牌 | 删除该文件夹 |
| `~/.claude/projects/`、`~/.claude/history.jsonl` | Claude Code 的对话记录和你输入过的内容 | 在 Claude 里删除相关对话；终端里运行 `claude purge` 加上这个文件夹的路径，可以删除对话记录。你输入过的内容可能仍留在 `history.jsonl` 里：这个文件涵盖你所有的 Claude Code 文件夹，可以手动删除 |

这个文件夹的设置关闭了 Claude 的自动记忆功能，因此除上面的对话记录外，与你健康有关的内容不会保存到 `notes/` 之外。

要从源头切断访问，到 <https://developer.ouraring.com> 删除你的应用，或在你的 Oura 账号里撤销它。对 Claude 说 `断开连接`，它会在你确认后替你撤销，并删除你 Mac 上的访问令牌；你的 Client ID 和 Client Secret 仍留在 `~/.oura-mcp`，直到你删除那个文件夹。

## 统计

本项目自身不加入任何统计或追踪。它所依赖的程序有各自的机制：Claude Code 会向 Anthropic 发送使用指标和错误报告，GitHub 和 npm 能看到下载请求。

## 联系方式

到 <https://github.com/Layton2617/ring-daybook/issues> 提 issue。不要附上健康数据、数据截图、令牌或 Client Secret。
