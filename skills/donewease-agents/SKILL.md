---
name: donewease-agents
description: Make or change an agent for the DoneWease desktop app - a small package (agent.yaml, instructions, scripts) that does one kind of job for the user, like writing quotes or checking a form. Use when the user asks for a DoneWease agent, or wants a skill, script or routine of theirs turned into one.
---

# DoneWease agents

**Read this page whole, not a summary.** It has exact commands and settings that a summary loses. If your fetch tool shortened it, get the text itself: `curl -fsSL https://raw.githubusercontent.com/tienhm0202/donewease/main/skills/donewease-agents/SKILL.md`

An agent does one kind of job for the user on their computer. It prepares the result; the user checks it and sends it. You write the agent, DoneWease checks it, and the user reviews and saves it. You never save or run it yourself. Talk to the user in their language.

## 1. Get the format

- **You have the tools of DoneWease** (`agent_guide`, `agent_get`, `agent_propose`): call `agent_guide`. It is the format of the version the user has installed. When it disagrees with this page, it is right.
- **You do not have them**: say so, and offer both ways.
  - Connect first: follow https://raw.githubusercontent.com/tienhm0202/donewease/main/skills/get-started.md, then come back here.
  - Without connecting: read [references/format.md](references/format.md) (https://raw.githubusercontent.com/tienhm0202/donewease/main/skills/donewease-agents/references/format.md), write the package as in step 5, and the user imports it.

## 2. Know the job

Whatever the user wrote after the link to this page is what they want the agent to do, or to change in it. If there is nothing, ask that first. Read every skill, folder, script or example they name. Then ask only what you cannot go on without, at most three questions at once. Usually worth knowing:

- What the user gives each time, and what the app can look up itself.
- What they want to get: an email draft, a file, a note.
- Where they want to look before it goes on.

To change an agent, call `agent_get` with its name and start from what is there.

## 3. Write it

- **One job.** Two jobs that are asked for at different times are two agents.
- **Needs** are what changes from one time to the next. What is always the same belongs in `instructions.md` or `files/`.
- **Steps** are what the user sees while it works: three to six, each a result they would recognise. Put a `who: you` step where a mistake would be expensive. The app stops there and shows the notes of the run; do not tell the agent to ask.
- **Instructions** say how a good colleague does this job: the order, the tone, what to avoid, what to do when something is missing. Say what to leave blank rather than guess.
- **Done when** are sentences someone can check by looking at the result. "Every price comes from the price list", not "The quote is good".
- **Permissions**: only what the job cannot do without. The user has to allow each one.
- Write names, steps and instructions in the user's language; ids and the agent's name in plain letters.

## 4. Turn a skill into an agent

| In the skill | In the agent |
|---|---|
| What `SKILL.md` says to do | `instructions.md`, only the part for this job |
| `references/`, templates | `files/`, named in the instructions |
| `scripts/` | `code/`, with `run code` in `can` |
| "Ask the user for…" | a need |
| "Show the user before…" | a `who: you` step |

Agents have no internet, and scripts have only python3 or node with their standard libraries. Change a script that needs more, or tell the user plainly what will not work. Scripts run from the agent's folder, like `python3 code/check.py`: use relative paths.

## 5. Hand it over

- **With the tools**: `agent_propose` with the whole `agent.yaml`, the files, and one line of why. To change an agent, send only the files that differ. If it answers with errors, fix all of them and send it again.
- **Without them**: write a folder with `agent.yaml` at its top, zip its contents (not the folder itself) as `<AgentName>.wease`, and tell the user to open Home > Agents > Import… in DoneWease.

Then tell the user in a few lines: the steps, what it may do, what you left out or could not check, and that nothing is saved until they review it. A suggestion waits on DoneWease's Home among the things to decide, and is gone when they quit the app.
