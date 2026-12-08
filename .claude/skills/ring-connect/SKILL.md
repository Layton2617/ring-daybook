---
name: ring-connect
description: One-time setup that connects your Oura Ring step by step in about 15 minutes, and the repair for a broken connection. Use for "connect", "connect my ring", "set up", a first "continue", "连接", "连接戒指", "重新连接戒指", "继续".
---

# /ring-connect

Takes no argument. Follow [connect.md](connect.md) from step 1.

- One step per message; wait for the person ("next", "done", "好了") before the next one.
- Safe to run again: every step first checks whether it is already done and skips if so. That is how a setup interrupted by a restart ("continue" / “继续”) picks up where it stopped, and how a broken connection is repaired.
- Commands and errors are the ones in `.claude/rules/data-source.md` (Commands, Failures), referred to by name. A command the person pastes goes in its own copy block, exactly as written there.
- Saying connect ends demo mode: from here on everything is the person's own setup, with no demo line.
- Tags and sessions are not part of this flow. They are mentioned once, in the last step.
- While a step waits for the person the reply carries no next-step line. The last step ends with the menu.

Never:

- ask for the Oura client secret, a token or the Mac password, or repeat a secret that was pasted here: it is typed only into the terminal;
- run the Connect, Re-authorize or Extra scopes command yourself: they need the person's terminal and browser;
- skip step 1 for someone who has not agreed to it;
- call the ring "connected" before step 7 has read a record from it.
