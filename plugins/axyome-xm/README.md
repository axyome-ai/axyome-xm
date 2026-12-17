# Axyome XM plugin for Claude Code

This plugin helps Claude Code use your Axyome XM memory. It adds:

- **an agent**, `xm-agent`, that answers questions about your past work from your memory before it reads the code;
- **five memory skills**: debugging with past errors (`memory-debug`), error patterns over time (`error-forensics`), code review with your history (`code-review-memory`), past decisions (`decision-recall`), and what you or an assistant changed, ran or worked on (`activity-recall`).

## It needs the Axyome XM extension for VS Code

The extension records the memory: the files you edited, the errors you hit, the terminal commands you ran, your commits, and your Copilot, Claude Code and Codex sessions, stored on your own machine. The plugin helps Claude Code use that memory. Without the extension, the agent and the skills tell you where the memory comes from and do not guess.

[Install Axyome XM from the VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=axyome-ai.axyome-ai-xm) (also on [Open VSX](https://open-vsx.org/extension/axyome-ai/axyome-ai-xm))

**Already using the extension?** It installs this plugin for you when you agree to connect Claude Code on first run. You have nothing to do.

## Where it works

The plugin works in Claude Code, on a computer where the extension is installed and connected to Claude Code. In the Claude apps (chat and Cowork), the memory tools are not available: the skills say so in one sentence instead of answering.

## Three things to ask

In Claude Code, ask in plain words:

- "What did I work on yesterday?"
- "Have I hit this error before?" followed by the error text you paste.
- "Why did we choose this approach, and what did we decide?"

## When it does not answer

- **The extension is not installed, or not connected to Claude Code.** The agent and the skills say that the memory is not available here. Install the extension and agree to connect Claude Code.
- **Recording is off.** Nothing is recorded until you press **Start recording** in the extension. Change it any time with **Axyome XM: Review Capture Settings**.
- **The memory has no data for the period you asked about.** Recording may have been off then, or the period may be before you installed the extension. The answer says so; it does not prove that nothing happened.

## Install from GitHub

In Claude Code:

```text
/plugin marketplace add axyome-ai/axyome-xm
/plugin install axyome-xm@axyome-ai
```

## Privacy

The plugin holds instructions only: it stores nothing and sends nothing anywhere. The extension stores your memory on your computer, and records only the sources you choose. See [Privacy](https://github.com/axyome-ai/axyome-xm#privacy).

## Support

Questions and problems: [GitHub issues](https://github.com/axyome-ai/axyome-xm/issues) or [axyome.ai/support](https://axyome.ai/support).

## License

The files of this plugin folder are under the MIT licence: see [LICENSE](LICENSE).

— Axyome.ai Team
