---
name: activity-recall
description: 'Use when the user asks what they or an AI assistant did, changed, created, ran or worked on: "what did I work on yesterday?", "which files did Copilot change?", "what did Claude Code edit this week?", "what commands did I run?". Answers from the Axyome XM memory first with axm_recall_activity, which filters by actor (copilot, claude, codex or editor), before searching files, logs or git.'
---

# Activity Recall

This skill answers questions about past activity from the developer's own memory: the files that changed, the commands that ran, and which assistant made a change. Files, logs and git show only part of that, and take longer to search.

## When to Use

- "What did I work on yesterday / this week?"
- "Which files did Copilot create or change in the last 7 days?"
- "What did Claude Code edit in this repository today?"
- "What commands did I run before the build failed?"
- "Who changed this file: me or an assistant?"

## Steps

1. **Ask the memory first.** If `axm_recall_activity` is not loaded yet, load it with tool search, and do not search files in the same turn. Then call it:
   - `hoursAgo` for the period (24 = one day, 168 = one week; the default is 24, the maximum 8760).
   - `actor` for who made the change: `copilot`, `claude` (Claude Code), `codex`, or `editor` (saved through the VS Code editor, not attributed to an assistant). Leave it out for everyone.
   - `eventType` for the kind of activity: `file`, `terminal`, `git` or `chat`. Leave it out for all kinds.
   - `limit` up to 100. The reply names the next `offset` when there is more.

   **If the tools are not available.** If tool search returns an error or no `axm_` tool, do not guess and do not search files instead: say in one line that the Axyome XM tools did not load in this chat. In VS Code, suggest asking `@xm <the question>`, which reads the same memory directly.

2. **Add the session view when it helps.** `axm_get_session_summary` gives the work of a session in one answer; `axm_search_sessions` finds the chat where something was asked.
3. **Report what the memory returned**, with dates, paths and who made each change. Say which tool and which filters you used.
4. **Only then look at files, logs or git**, and only if the user wants more or the memory has nothing for the period.

## Rules

- Do not search files, logs or git before step 1, even when they are at hand. The memory already holds who changed what and when.
- With an `actor`, results that have no "changed by" (context, commits, diagnostics) are left out. Say so if the user asked for those.
- If the memory tools are not available in this session, say so in one sentence: the memory comes from the Axyome XM extension for VS Code, and the tools appear once it is installed and connected to this assistant. Do not guess past activity.
- If the memory has no data for the period, say that. It does not prove that nothing happened: recording may have been off, or the period may be outside the history kept.
- Memory is a lead, not evidence: check a recalled fact against the current files before stating it as true.
- Other tools are listed by `axm_list_available_tools`.

## Example

User: "Which files did Copilot change this week?"

```
axm_recall_activity  actor="copilot"  eventType="file"  hoursAgo=168  limit=100
→ 2 file changes, changed by: copilot
   2026-11-25 19:30  create  notes/REPOSITORY-ANALYSIS.md
   2026-11-25 19:31  create  notes/QUICK-REFERENCE.md
```

Answer: "The memory attributes two file changes to Copilot this week, both on 25 November: it created `notes/REPOSITORY-ANALYSIS.md` and `notes/QUICK-REFERENCE.md`. I asked `axm_recall_activity` for file changes by Copilot over the last 168 hours. It shows no other change by Copilot in that period."
