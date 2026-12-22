# K-Agent01

**A tiny team of cute AI agents that lives in the corner of your screen.**

Each agent is a little 3D blob with its own face, colour, job and personality. Click one to chat. The CEO can hand tasks to the others, a reviewer checks the work, and you can watch each step as it happens.

![An agent looks something up and shows every step](images/demo.gif)

## Meet the team

| | Agent | Role | What they do |
|---|---|---|---|
| 🔵 | **Blue** | CEO | Your stand-in. Splits big requests into tasks, hands them to the team, and combines the answers into one plan. |
| 🟡 | **Yellow** | COO | Plans, checklists and follow-ups. Never guesses dates. |
| 🔴 | **Red** | CTO | Code, tools and debugging, step by step. |
| 🟢 | **Green** | CQO | The reviewer. Reads finished work with fresh eyes and says PASS or what to fix. |

Want more? Press **+** to make your own agent: pick a shape, a face, a colour, a name, a job and a personality.

<p>
  <img src="images/chat-coo.png" width="49%" alt="Yellow's shopping list, checked by Green, with a card asking what to remember">
  <img src="images/chat-cto.png" width="49%" alt="Red prepared a Claude Code job that waits for you to press Run">
</p>

*Left: a finished list, checked by Green, with a card asking what is worth remembering. Right: a job for your computer that waits until you press Run.*

## Features

**Chat**
- **Live steps**: see what an agent is doing (searching, reading, asking a teammate). The steps stay folded above the answer.
- **One chat per agent**, each with its own model and effort level.
- **Attach files**: images, PDFs and text files.
- **Reply point by point**: quote several parts of a message and answer each one.
- **Web search** for quick facts, with sources (runs through Claude Code on your computer).

**Teamwork**
- **The CEO delegates** to teammates in parallel, and agents can pass work to each other.
- **Reviews**: finished work goes to Green. Fixes go back by themselves, up to 3 rounds.
- **Projects**: group chats under a project with shared memory and a dated progress log.
- **Weekly update**: the CEO writes a short journal of your week (or type `/week`).

**Memory you control**
- After a piece of work, a **"Worth remembering?"** card suggests what to save. You choose.
- **Lessons** from your feedback, and **playbooks** for jobs you do again and again.
- **Search old chats**, including cleared ones, for about 6 months.

**Works with your computer (optional)**
- **Claude Code jobs**: an agent prepares a job for a folder you choose, and it only starts when you press **Run**.
- **Big team**: longer research runs in the background, and the result comes back to the chat.
- **Quick actions**: run the same build again with one click, without using Claude.

**The window**
- Floats on top and **sits in any corner**: drag the icon to move it.
- **Shrinks to a small icon** when you click another window. Use the pin to keep it open.
- `Ctrl + Shift + Space` shows or hides it.

## On your phone

Open the same artifact in the Claude app on a phone or tablet. Chats and memory are shared with the desktop app.

<p align="center">
  <img src="images/phone-screens.png" width="70%" alt="Home screen and a chat on a phone">
</p>

<p align="center"><em>Left: who is working and who needs you. Right: a chat with Yellow.</em></p>

## Try it yourself

1. In the Claude desktop app, open a chat and attach `index.html`.
2. Ask Claude: *"Create an artifact from this file, with the `desktop`, `sample` (images and web search on) and `db` (owner only) capabilities."*
3. Open the artifact, choose **Install as app** from its menu, then open the app and allow what you want to use.
4. Optional: to let agents work on files, install [Claude Code](https://claude.com/claude-code), then edit an agent and set its **main work folder**.

You need a Claude plan with artifacts and the Claude desktop app. The desktop features are made for and used on **Windows**. The chat uses your own Claude usage. Platform features may change.

## Before you allow full access

The app asks for **full access** so it can start Claude Code. This lets it read and write files and run programs on your computer. If you say no, chatting still works, but Claude Code jobs, the big team, quick actions and web search on the desktop do not.

- A Claude Code job starts only when you press **Run**, and is told to stay in the folders you set.
- Common delete commands and `git push` are blocked in those jobs. That lowers the risk but is not a sandbox.
- Big team research starts by itself while the app is open. It can use the web and write notes in its own job folder.
- Use a folder with a backup, and read a task before you run it.

## How it works

K-Agent01 is a single `index.html` that runs as a **Claude artifact**. There is no server and no API key.

| Capability | Used for |
|---|---|
| `sample` | Talking to Claude for each agent, with tools for memory, search and teamwork |
| `db` | Saving agents, chats, memory and projects (private to you) |
| `desktop` | The floating window, shortcut, tray icon, notifications and Claude Code |

```
You ──► Blue (CEO) ──► Yellow (COO) ──┐
                  └──► Red (CTO) ─────┤
                                      ▼
          one plan ◄── Blue ◄── Green (CQO) checks it
```

What an agent remembers is easy to read and edit:

<p>
  <img src="images/memory.png" width="49%" alt="Shared facts, playbooks and what each agent knows">
  <img src="images/new-agent.png" width="49%" alt="Make a new agent">
</p>

*Screenshots use a demo team with made-up chats.*

## Ideas to build on

- Connect an agent to your own tools (calendar, notes, task manager) through Claude connectors.
- macOS support for the Claude Code features.
- More shapes, faces and little animations.

Pull requests and forks are welcome.

## Credits

I designed the agents, features and workflows and tested every version. The code was written with Claude.

## License

MIT
