<div align="center">
  <h1>Axyome XM</h1>
  <p><strong>One memory for Copilot and Claude Code, on your machine.</strong></p>

  <p>
    <a href="https://marketplace.visualstudio.com/items?itemName=axyome-ai.axyome-ai-xm"><img src="https://img.shields.io/badge/Install-VS%20Code%20Marketplace-007ACC?style=for-the-badge" alt="Install from the VS Code Marketplace" height="40" /></a>
    <a href="https://open-vsx.org/extension/axyome-ai/axyome-ai-xm"><img src="https://img.shields.io/badge/Install-Open%20VSX-A60EE5?style=for-the-badge" alt="Install from Open VSX" height="40" /></a>
  </p>
  <p><a href="https://marketplace.visualstudio.com/items?itemName=axyome-ai.axyome-ai-xm"><strong>Install from the VS Code Marketplace</strong></a> or run <code>code --install-extension axyome-ai.axyome-ai-xm</code>. Also on <a href="https://open-vsx.org/extension/axyome-ai/axyome-ai-xm">Open VSX</a>.</p>
  <p>Your AI forgets between chats. Axyome XM remembers what actually happened: the files you edited, the errors you hit, the terminal commands you ran, your commits, and your Copilot, Claude Code and Codex sessions. Copilot and Claude Code read the same memory, so you can ask <code>@xm</code> in Copilot Chat, or ask Claude Code, "how did I fix that error last week?"</p>
  <p><strong>Free</strong> keeps the last 30 days. <a href="#plans">Pro</a> keeps all of it.</p>

  <a href="https://www.youtube.com/watch?v=M3rhIDkSv9M">
    <img src="docs/images/demo-video.png" alt="Watch the 2.5-minute Axyome XM product demo on YouTube" width="720" />
  </a>

  <p>
    <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey" alt="Platform" />
    <img src="https://img.shields.io/badge/MCP%20Tools-54-brightgreen" alt="MCP Tools" />
    <img src="https://img.shields.io/badge/privacy-local--first-success" alt="Privacy" />
  </p>
</div>

---

## What is Axyome XM?

- **Remembers.** The files you edited, the errors you hit, the terminal commands you ran, your commits, and your Copilot, Claude Code and Codex sessions. Ask about it in plain words, or replay any past coding day in Time Machine.
- **Local.** Your activity is recorded and stored on your own machine. No third-party analytics. See [Privacy](#privacy).
- **Works with Copilot and Claude Code.** Both can recall your history and tell you which assistant changed a file. In Copilot Chat, ask `@xm` or let Copilot use the memory tools. With your agreement on first run, Claude Code connects to the same memory and gets an agent and five memory skills. Codex sessions are recorded too and appear in the dashboard beside the other two.
- **Not just notes.** An assistant's own memory keeps the notes it chooses to write down. Axyome XM records the work itself, so the answer comes from what you did.

---

## Demo

▶ **[Watch the 2.5-minute product demo](https://www.youtube.com/watch?v=M3rhIDkSv9M)**: live product, real data, recorded in VS Code.

> *"What was that async error I fixed last week?"*

Within seconds, your AI assistant retrieves the exact file, error message, and the fix you applied - without you searching through logs or git blame.

-> [Full demo walkthrough](docs/demo.md)

---

## Key Features

| Feature | What it does |
|---------|-------------|
| **Persistent Memory** | Captures files, errors, commands, and commits across every session |
| **Keyword Search** | FTS5 keyword search over activity, decisions and chat history, ranked by match and recency |
| **XM Wiki** | Auto-generates a searchable knowledge base from your sessions |
| **Session Analytics** | ATI score, productivity heatmap, tool usage breakdown |
| **Achievement System** | 10 badges: Prompt Master, Week Streak, Memory Champion and more |
| **54 MCP Tools** | Full `axm_*` tool suite - ask AI to search, recall, and log for you |
| **Time Machine** | Replay any past coding day chapter by chapter |
| **Copilot, Claude Code, Codex** | Dashboard compares the three assistants side by side |
| **Token use** | Today's Claude Code, Codex and Copilot output tokens in the status bar; one click opens the per-model view |
| **Local-first** | Your data stays on your machine. Nothing is sent anywhere unless you sign in — see [Privacy](#privacy). |

---

## Install

Search for **Axyome XM** in the Extensions view (`Ctrl+Shift+X`) and install it, or run:

```bash
code --install-extension axyome-ai.axyome-ai-xm
```

In editors that install extensions from [Open VSX](https://open-vsx.org/extension/axyome-ai/axyome-ai-xm), search for Axyome XM there.

-> [Detailed install guide with platform notes](docs/install.md)

### Claude Code plugin

The extension installs the Axyome XM plugin for Claude Code for you: an agent and five memory skills. You can also add it from GitHub in Claude Code:

```text
/plugin marketplace add axyome-ai/axyome-xm
/plugin install axyome-xm@axyome-ai
```

The plugin helps Claude Code use your memory; the extension is what records it. Install the extension first.

---

## Quick Start

After installing, Axyome XM activates automatically:

1. **Choose what is recorded.** A panel lists every source with what it stores; nothing is
   recorded until you press **Start recording** ("Recommended" turns them all on).
2. **Follow "Get started with Axyome XM"** (VS Code's Welcome page, or **Welcome: Open
   Walkthrough...**): it checks that Copilot can reach the Axyome XM MCP server and imports your
   own commits of the last 90 days, so memory has something to recall on day one.
3. **Ask Copilot** in Agent mode: **"What did I work on this week?"** The walkthrough's last step
   opens the chat with the question filled in.
4. Open the Dashboard from the **Axyome XM** icon in the Activity Bar (or `Ctrl+Shift+Alt+M`).
   **Axyome: Start Onboarding** offers a quick or full tour of the features.

-> [Complete onboarding guide](docs/onboarding.md)

---

## Tutorials

Step-by-step guides that end with something working.

| Tutorial | For | Time |
|----------|-----|------|
| [Vibe coding with Copilot and Axyome XM](docs/tutorials/vibe-coding-with-copilot.md) | Business users, no coding experience | 30 min |
| [A small tool built over a week](docs/tutorials/tool-over-a-week.md) | Business users who did the first tutorial | 3 × 30 min |
| [Hand your prototype to developers](docs/tutorials/handover-to-developers.md) | Business users with a working prototype | 45 min |
| [Debug with memory](docs/tutorials/debug-with-memory.md) | Junior developers | 30 min |
| [A feature across three days](docs/tutorials/feature-across-three-days.md) | Intermediate developers | 3 × 30 min |
| [One memory for Copilot and Claude Code](docs/tutorials/one-memory-for-copilot-and-claude-code.md) | Senior developers using Claude Code | 45 min |

-> [All tutorials](docs/tutorials/README.md)

---

## Dashboard

![Axyome XM dashboard - Home tab](docs/images/dashboard-home.png)

8 tabs: Home, Activity, AI, Quality, Intel, Wellness, Replay and System.

**Token use.** The status bar shows the output tokens Claude Code, Codex and Copilot produced today. Click it to open the AI tab, with tokens per model and the share that came from Claude Code subagents. For Copilot, XM counts the requests for which Copilot recorded tokens. Axyome XM does not track plan limits.

-> [Dashboard tour with screenshots of every tab](docs/dashboard.md)

---

## Requirements

| Requirement | Minimum |
|-------------|---------|
| VS Code | 1.123.0+ |
| GitHub Copilot or Claude Code | At least one, to use your memory from chat |
| Codex | Optional: its sessions are recorded and shown in the dashboard |
| Node.js | Not required - binary is embedded |

---

## Platform Support

| Platform | VSIX Size |
|----------|-----------|
| Windows (win32-x64) | ~27 MB |
| Linux (linux-x64) | ~32 MB |
| macOS Intel (darwin-x64) | ~30 MB |
| macOS Apple Silicon (darwin-arm64) | ~28 MB |

Sizes measured on the 1.2.18 build.

---

## MCP Tool Suite

Axyome XM ships with **54 MCP tools** (`axm_*`) served by an embedded MCP
server, so GitHub Copilot can use them without manual setup.

**Tool diet.** To keep every request small, the server lists 12 core tools by
default (recall, session summary, context snapshot, error forensics, similar
errors, decisions, past chat sessions, observations, hybrid search, health and
tool discovery). Set
`axyomeXM.mcp.toolset` to `all` to list all 54. Tools that are not listed still
run when called by name, and `axm_list_available_tools` names what is hidden.

**What it writes into your workspace.** Nothing without asking. The extension registers its MCP
server with VS Code, so Copilot lists **Axyome XM** without a `.vscode/mcp.json` in your
repository. It then offers to add `AGENTS.md`, `.github/agents/memory.md` and recommended VS Code
settings (Configure All / Choose... / Skip / Don't Ask Again); skipping or dismissing the prompt
writes nothing. **Axyome XM: Configure Workspace for AI Memory** runs the same setup later.

```
axm_recall_activity        - Ask what you worked on, changed or ran
axm_get_session_summary    - Summarize what you worked on
axm_find_similar_errors    - Check if you've seen this bug before
axm_search_decisions       - Find out why you chose something
axm_log_decision           - Remember a decision or preference
axm_health                 - Check that your memory is working
... 12 tools by default, all 54 with the setting axyomeXM.mcp.toolset = "all"
```

-> [Full MCP tool reference](docs/mcp-tools-reference.md)

---

## Plans

| Plan | Price | History you can see | Devices |
|---|---|---|---|
| Free | $0 | The last 30 days | 1 |
| Pro | $9/month | All of it | Up to 5 |

Every feature works on every plan, and a plan never deletes your data — it only changes how much
history you can see. Axyome XM runs as a 30-day preview first; after that, a free account is
needed to keep using it. Details: [app.axyome.ai/pricing](https://app.axyome.ai/pricing).

Only need to find and export your chats? [Axyome Lite](https://marketplace.visualstudio.com/items?itemName=axyome-ai.axyome-lite)
is free and open source, needs no account, and lists your Copilot, Claude Code and Codex chats and saves them as Markdown.

---

## Privacy

- **100% local storage.** On Free and Pro, your activity is stored only on your computer. One exception: if you join a team, the team receives daily totals (numbers only). A team on a paid plan can instead choose to receive its members' full activity, with secrets removed; you are told before you join, and when a team switches to it.
- **Nothing is recorded until you choose.** On first run a panel lists every capture source (Claude Code,
  Codex, Copilot chat and agent edits, files, git, terminal, editor, selections, problems, debug, tasks, coding
  time) with one line saying what it stores. **Recommended** turns them all on, every source has its own
  switch, and nothing is recorded until you press **Start recording**. Change it any time with
  **Axyome XM: Review Capture Settings**.
- **No account, no network by default.** Without an account, Axyome XM makes no calls to Axyome servers. It
  contacts GitHub only if you turn on a GitHub setting (see [Network](#network)). There are no third-party
  analytics, and the built-in MCP server makes no network calls at all.
- **Secrets are redacted.** Terminal commands, their output and editor selections pass through automatic secret
  redaction before they are stored.

### What is recorded, on your computer only

| Data | Stored | In "Recommended" |
|------|:------:|:----------------:|
| File paths and file events | Yes | Yes (`axyomeXM.captureFiles`) |
| Error and warning messages from the Problems panel | Yes | Yes (`axyomeXM.captureDiagnostics`) |
| Git commits and messages | Yes | Yes (`axyomeXM.captureGit`) |
| Your own commits of the last 90 days, read once ([below](#git-history-import)) | Yes | With Git, on a new install |
| Terminal commands and their output (redacted) | Yes | Yes (`axyomeXM.captureTerminal`) |
| Editor selections (redacted) | Yes | Yes (`axyomeXM.captureSelectedText`) |
| Copilot chat sessions | Yes | Yes (`axyomeXM.captureChatSessions`) |
| Claude Code prompts, replies and tool calls | Yes | Yes (`axyomeXM.capture.claudeCode.enabled`) |
| Codex prompts, replies, tool calls, shell commands, file edits and token use, read from Codex's own session files | Yes | Yes (`axyomeXM.capture.codex.enabled`) |
| File **contents** | Not read from disk, with one exception: once, on a new install, a copy of four project files is saved so your assistant has context from day one (`README.md`, `AGENTS.md`, `.github/copilot-instructions.md`, `package.json`). Excerpts are kept when an AI assistant's tool call or chat reply contains them (tool arguments up to 8 KB, tool results up to 512 bytes, chat code blocks) | The four files: once you press **Start recording**. Excerpts: with the AI sources above |
| Clipboard | Never read | — |
| Keystrokes | Only counted, never stored | — |

Before you choose, nothing in this table is recorded.

### Secret redaction

Before a terminal command, its output or an editor selection is stored, values matching the redaction patterns
are replaced with `[REDACTED]`. The default patterns cover assignments to names containing `api_key`,
`apikey`, `secret`, `password`, `token`, `credential` or `auth` (for example `API_KEY=...`,
`password: ...`), bearer tokens, and variables starting `aws_`, `azure_`, `gcp_`, `github_` or `npm_`.
Add your own with the `axyomeXM.terminalRedactPatterns` setting. To stop terminal capture, switch
**Terminal** off in **Axyome XM: Review Capture Settings**.

### Git history import

So that memory has something to recall on day one, a new install with **Git** on reads your own
commits of the last 90 days once, after you choose what is recorded: hash, message, time, branch and
per-file line counts. Commits by other authors are left out, and imported commits are not counted as
work done with AI. Set `axyomeXM.history.gitDays` to `0` to skip it, or change the number of days;
**Axyome XM: Import Git History** runs it on demand.

### Where your data lives

| OS | Folder |
|----|--------|
| Windows | `%APPDATA%\Code\User\globalStorage\axyome-ai.axyome-ai-xm\` |
| Linux | `~/.config/Code/User/globalStorage/axyome-ai.axyome-ai-xm/` |
| macOS | `~/Library/Application Support/Code/User/globalStorage/axyome-ai.axyome-ai-xm/` |

It holds the database `axyome-xm.db` (with its journal files). Backups are kept elsewhere, see below.

### Where your backups live

Axyome XM keeps its automatic backups outside VS Code's extension storage, so uninstalling or updating
the extension never deletes them.

| OS | Backup folder |
|----|---------------|
| Windows | `%APPDATA%\Code\User\axyome-ai.axyome-xm\backups` |
| macOS | `~/Library/Application Support/Code/User/axyome-ai.axyome-xm/backups` |
| Linux | `~/.config/Code/User/axyome-ai.axyome-xm/backups` |

- **Open it:** run **Axyome XM: Open Backup Folder**.
- **Choose another folder:** set `axyomeXM.backup.location` to a full path (outside VS Code's
  `globalStorage` folder), then reload the window. Up to 5 recent backups are kept
  (`axyomeXM.backup.retention`).
- **Pro: a copy in your cloud folder.** You can also keep a copy of each backup in a cloud-synced folder
  you choose, such as OneDrive, Google Drive, Dropbox or iCloud Drive (`axyomeXM.backup.cloudFolder`).
  Your cloud app uploads it; Axyome XM never connects to the cloud provider. Nothing leaves your
  computer unless you choose a folder.
- **Remove them:** **Axyome XM: Delete All My Data** also deletes the backups.

### Network

| When | Destination | What |
|------|-------------|------|
| You are signed in | `api.axyome.ai` | Sign-in, plan check (when VS Code starts, when its window regains focus and about every 4 hours), device registration (a device ID, its name, platform and version numbers) |
| You turn on **GitHub CI runs** (`axyomeXM.ci.githubPoller.enabled`, off by default) | `api.github.com`, through the GitHub CLI (`gh`) and its sign-in | The GitHub Actions runs of the repositories you work in, every 15 minutes; nothing from your memory is sent |
| You click a link | `app.axyome.ai`, in your browser | Sign-in, pricing and billing pages |

Signed out, Axyome XM makes no calls to Axyome servers. VS Code itself may check the Marketplace for
updates; that is VS Code, not Axyome XM.

### Your data, your control

- **Take a copy:** **Axyome XM: Export All My Data** writes every table to JSON and Markdown in a folder
  you choose.
- **Delete everything:** **Axyome XM: Delete All My Data** (type `DELETE` to confirm) deletes the
  database contents, backups and queued events on this computer. Uninstalling the extension removes its
  database folder, but not the backups, which are kept elsewhere so you can restore; the
  [uninstall and data removal guide](docs/uninstall.md) lists what is stored and where.
- **Clear captured events only:** **Axyome XM: Clear Captured Events**.

### Reporting a security issue

Please do not open a public issue for a security problem. Email **security@axyome.ai** with a
description, the steps to reproduce and the impact.

---

## Documentation

| Doc | Description |
|-----|-------------|
| [Install](docs/install.md) | Installation, platform notes, troubleshooting |
| [Onboarding](docs/onboarding.md) | Your first 10 minutes |
| [Tutorials](docs/tutorials/README.md) | Step-by-step guides, starting with vibe coding for business users |
| [Dashboard Tour](docs/dashboard.md) | Every tab, with screenshots |
| [MCP Tools Reference](docs/mcp-tools-reference.md) | All 54 `axm_*` tools |
| [Tips & Tricks](docs/tips.md) | Power-user workflows |
| [FAQ](docs/faq.md) | Common questions answered |
| [Privacy](#privacy) | What is (and isn't) collected |
| [Uninstall and data removal](docs/uninstall.md) | Export, delete everything, uninstall |
| [Demo Scenarios](docs/demo.md) | Concrete use cases |
| [Changelog](CHANGELOG.md) | Release history |

---

## Support

- [Bug Reports](https://github.com/axyome-ai/axyome-xm/issues/new?template=bug_report.yml)
- [Feature Requests](https://github.com/axyome-ai/axyome-xm/issues/new?template=feature_request.yml)
- [Questions](https://github.com/axyome-ai/axyome-xm/issues/new?template=question.yml)
- [Website](https://axyome.ai)

---

## License

Proprietary (c) [Axyome](https://axyome.ai) - All rights reserved.  
The Claude Code plugin in our GitHub repository (`plugins/axyome-xm`) is under the MIT licence.  
See [LICENSE](LICENSE) for details. Third-party components and their licences are listed in
`THIRD-PARTY-NOTICES.txt`, shipped with the extension.
