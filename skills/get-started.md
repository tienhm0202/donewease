---
name: donewease-get-started
description: |-
  Hand your AI this page to set up DoneWease: check the app, connect it over MCP,
  add the DoneWease skills, then do one useful thing with it.
title: Set up DoneWease for your AI
url: https://raw.githubusercontent.com/tienhm0202/donewease/main/skills/get-started.md
---

# Set up DoneWease for your AI

**Read this page whole, not a summary.** It has exact commands and settings that a summary loses. If your fetch tool shortened it, get the text itself: `curl -fsSL https://raw.githubusercontent.com/tienhm0202/donewease/main/skills/get-started.md`

DoneWease is a desktop app for email, calendar, tasks and notes. Connected to it, you can read what the user has there, prepare emails and tasks, and write agents that do a kind of job for them. The user sends, approves and saves everything themselves.

## How to run

Go through sections 1 to 4 once per computer and AI app. Skip what is already done: if you have the DoneWease tools (`home_next`, `agent_guide`), go straight to section 3.

- Talk to the user in their language. Give one step at a time and wait for them where a step is theirs.
- Do what you can yourself. Installing the app, pressing buttons in DoneWease and anything that asks for a password are the user's.
- The user's prompt usually carries their connection: an address on this computer and an `Authorization` header with a secret token. Use it only to connect the app you run in. Never repeat the token in a reply, put it in a link, or write it in a project file or anything that is shared or committed.
- If a step is blocked, say why and go on with the rest.

## 1. Check the app

Ask whether DoneWease is installed and open, or look for it:

- Linux: `dpkg -s done-wease`
- macOS: `ls -d /Applications/DoneWease.app`
- Windows: look for DoneWease in the Start menu

If it is missing, give the user the file for their system from https://github.com/tienhm0202/donewease/releases/latest and the install steps in https://github.com/tienhm0202/donewease#install. They install it, open it and add a mail account.

Connecting AI apps is part of DoneWease Pro.

## 2. Connect

**The prompt has an `Address` and a `Header` line**: add a server named `DoneWease` to the settings of the app you run in, for the user and not for one project. `ADDRESS` and `HEADER_VALUE` (starting with `Bearer`) below stand for theirs.

| App | What to do | Then |
|---|---|---|
| Claude Code | `claude mcp add --scope user --transport http DoneWease ADDRESS --header "Authorization: HEADER_VALUE"`. If `claude mcp list` shows it under `DoneWease`, `donewease` or `donebox`, first `claude mcp remove --scope user` that name | Start a new session |
| Codex | `~/.codex/config.toml` (in `$CODEX_HOME` if that is set): `[mcp_servers.DoneWease]` with `url = "ADDRESS"` and `http_headers = { Authorization = "HEADER_VALUE" }` | Start a new session |
| Cursor | `~/.cursor/mcp.json`, under `mcpServers`: `"DoneWease": { "url": "ADDRESS", "headers": { "Authorization": "HEADER_VALUE" } }` | Check that it is on in Cursor Settings > MCP |
| Windsurf | `~/.codeium/windsurf/mcp_config.json`: as Cursor, with `serverUrl` in place of `url` | **Refresh** in Cascade's MCP panel |
| Gemini CLI | `~/.gemini/settings.json`: as Cursor, with `httpUrl` in place of `url` | Restart it; `/mcp` lists DoneWease |
| VS Code with Copilot | The user's `mcp.json` (command **MCP: Open User Configuration**), under `servers`: as Cursor, plus `"type": "http"` | In Copilot Chat, agent mode, tick DoneWease in the tools list |
| Another app | Its own MCP settings, as a server over HTTP | Restart it |

Before you change a file, make a copy beside it. Keep everything else in it, and replace an older entry (`DoneWease`, `donewease` or `donebox`) instead of adding a second one. If you may not change it, or you run in Claude Desktop, use the buttons below.

**There are no such lines, or you cannot do it yourself**: ask the user to open **Settings > AI > AI apps** in DoneWease, turn on **Connect AI apps to DoneWease**, and either press **Copy setup prompt** and paste it to you (version 0.9.7 and older do not have that button), or press **Add** on your app's row and do what it says. Claude Code has no Add: its row shows a command to run in a terminal. In Claude Desktop, **Add** opens Claude's own dialog: they press **Install** there.

DoneWease must be open while you use it. If a new session is needed, tell the user to say there: "Go on setting up DoneWease", with the link to this page. You will go on from section 3.

## 3. Check the connection

Call `home_next`. It only reads. Then:

- **It answers**: connected.
- **"DoneWease isn't running"**: ask the user to open it.
- **Unauthorized**: the token has changed. The user copies the setup prompt again and you replace the entry, or they press **Update** on your app's row in Settings > AI > AI apps.
- **No such tool**: section 2 is not done, or your app needs its restart.
- **You have `home_next` but no `agent_guide`**: this version (0.9.7 or older) cannot take agents from you. Everything else works. Check the releases page for a newer one.

People may appear as labels like "Minh (Acme · COO)" and addresses as stand-ins like EMAIL_K7Q2MX. DoneWease hides personal details from AI apps and puts them back for the user. Use them as they are.

## 4. Add the skills

They teach you how to work with DoneWease in later sessions. With a terminal and Node.js:

```sh
npx skills add tienhm0202/donewease --global
```

Pick the current app if it asks. `npx skills update` gets newer versions later. Ask the user before you install Node.js. Without a terminal, skip this: the tools explain themselves, and the pages below can be read when needed.

| Skill | For |
|---|---|
| [donewease](https://raw.githubusercontent.com/tienhm0202/donewease/main/skills/donewease/SKILL.md) | Mail, contacts, tasks, notes, chats and planning the day |
| [donewease-agents](https://raw.githubusercontent.com/tienhm0202/donewease/main/skills/donewease-agents/SKILL.md) | Making or changing an agent |

## Report

Tell the user only what you have checked:

```text
DoneWease is ready
App: <installed and open | blocked: reason>
Connection: <home_next answered | blocked: reason>
Skills: <installed for <app> | skipped: reason>
Next: <what they can ask now>
```

## What to do first

Offer these three, in the user's language, and do the one they pick:

1. **"What should I do next?"** Call `home_next` and answer in one sentence.
2. **"Prepare replies to what needs me."** Call `home_needs_you`, read each thread, and prepare drafts with `mail_prepare_send`. The user reviews and sends them on Home.
3. **"Make an agent for something I do often."** Read the donewease-agents skill above and follow it. Good candidates: a skill or script the user already has, or a kind of email they write every week.

## Problems

Report a problem at https://github.com/tienhm0202/donewease/issues. Leave out names, addresses, message text and the token.
