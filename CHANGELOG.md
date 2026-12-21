# Changelog

All notable changes to Axyome XM are listed here. Maintained by the Axyome.ai Team.

---

## [1.2.25] - 2026-12-21

- **The Time Machine has past days from the first day.** Its date list also holds earlier days on which you made commits or used Copilot, Claude Code or Codex. A day from before you installed Axyome XM shows your commits and says that it was not recording yet.
- **Text stored by older versions is checked too.** Once after the update, in the background, recognised keys and passwords are removed from the history already on your computer. Backups made before that keep the old text: newer backups replace the regular ones over time, and any other copy stays until you delete it.

## [1.2.21] to [1.2.23] - 2026-12-18 to 2026-12-20

- **Copilot tokens are counted.** Where Copilot records them, they appear in the status bar and on the AI tab, beside Claude Code and Codex.
- **More kinds of keys and passwords are recognised and hidden**, such as Google, Stripe, npm, GitLab and Hugging Face keys, and a password in a URL.
- **The dashboard's repository filter is ready as soon as VS Code starts.**
- **If you join a team,** the team receives your daily totals (numbers only). A team on a paid plan can choose to receive more; the [README](README.md#privacy) says what. **System > Account** shows what is shared.

## [1.2.18] - 2026-12-15

- **Copilot replies are saved in full**, even when VS Code restarts right after the reply.
- **When Copilot cannot load the memory tools, the skills say so and point to `@xm`**, which answers from the same memory.
- **The Marketplace listing shows the agent tools** Axyome XM gives Copilot.

### Requirements

VS Code 1.123 or later, on Windows, Linux or macOS.

## [1.2.17] - 2026-12-14

- **You stay signed in after a restart**, however long ago you signed in.

## [1.2.16] - 2026-12-02

- **Token use in the status bar.** Today's Claude Code and Codex output tokens. Hover for today and the last 7 days per model, and the share used by subagents; click to open the AI tab on Models.
- **A fifth memory skill, `activity-recall`,** for Claude Code and Copilot: questions about what you or an assistant changed, ran or worked on go to the memory first.
- **The Claude Code plugin follows every upgrade** of the extension.

## [1.2.15] - 2026-11-29

- **Time Machine's Day view shows the whole local day**, from 00:00 to 23:59, with up to 20,000 events.
- **Time Machine counts real test runs and git operations only.**
- **A decision's reason is kept** and found by decision search.
- **System > Account opens faster.**
- **Intel** shows your level and score, and "Great Work!" from a score of 80.
- **Quality > Files** leaves out temporary scratchpads and test folders.

## [1.2.13] to [1.2.14] - 2026-11-26

- **The AI tab opens faster** on "All", "Month" and "Week", and says "Loading…" while its figures are built.

## [1.2.10] to [1.2.12] - 2026-11-24 to 2026-11-25

- **Files Codex writes from a shell or PowerShell command are recorded as Codex edits.**

---

## [1.0.23] - Pre-release

The first public version of Axyome XM.

### What you get

- **A flight recorder for AI-assisted coding.** Files, errors, terminal commands and their output, commits, and your Copilot and Claude Code sessions, stored on your computer. Nothing is recorded until you choose in the first-run panel.
- **Recall in plain words.** Ask what you worked on or what changed. Axyome XM says which assistant changed a file.
- **GitHub Copilot.** Ask `@xm` in Copilot Chat, or let Copilot use the memory tools, skills and agent.
- **Claude Code.** With your agreement on first run, Claude Code connects to the same memory and gets an agent and three memory skills.
- **Time Machine and the dashboard.** Replay any past coding day and see your activity at a glance.
- **Secrets are redacted** from terminal commands, their output and editor selections before they are stored.

### Plans

- **Free:** the last 30 days of history, 1 device.
- **Pro, $9/month:** all your history, up to 5 devices.

### Requirements

VS Code 1.139.0 or later, on Windows, Linux or macOS.
