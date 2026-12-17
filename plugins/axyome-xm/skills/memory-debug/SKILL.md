---
name: memory-debug
description: 'Memory-enhanced debugging skill for axyome-xm. Use when investigating errors, exceptions, or issues. Searches past errors via axm_find_similar_errors, reads their history via axm_get_error_forensics, checks past decisions via axm_search_decisions, and provides evidence-based debugging using Axyome XM tools.'
---

# Memory-Enhanced Debugging

This skill provides a systematic debugging workflow that leverages AI memory to accelerate root cause analysis.

## When to Use

- User encounters an error, exception, or unexpected behavior
- User asks "have I seen this before?"
- User is debugging a regression
- User pastes a stack trace or error message

## Debugging Workflow

### Phase 1: Memory Recall (MANDATORY — do this first)

1. **Search for similar past errors**:
   ```
   axm_find_similar_errors(errorText="<the error text>", limit=5)
   ```

   **If the tools are not available.** If tool search returns an error or no `axm_` tool, do not guess and do not search files instead: say in one line that the Axyome XM tools did not load in this chat. In VS Code, suggest asking `@xm <the question>`, which reads the same memory directly.

2. **Get error forensics context**:
   ```
   axm_get_error_forensics(hoursAgo=48, includeResolved=true)
   ```

3. **Check what was decided or done before**:
   ```
   axm_search_decisions(query="<error keywords>")
   axm_recall_activity(query="<error keywords>")
   ```

4. **Optional, full toolset only.** These tools are not listed by default. If they are not in your tool list, find them with `axm_list_available_tools`, or skip this step:
   ```
   axm_search_patterns(query="<error keywords>")
   axm_get_antipattern_stats(hoursAgo=168)
   axm_get_file_hotspots(hoursAgo=168)
   ```

### Phase 2: Git-First Investigation

```bash
git status                           # Check for uncommitted changes
git diff <affected-file>             # What changed locally?
git log --oneline -10 -- <file>      # Recent commit history
```

### Phase 3: Analyze & Fix

Use evidence from Phase 1 and 2 to:
- Identify if this is a known issue vs. new
- Compare with past resolution strategies
- Apply the fix that worked before (if applicable)

### Phase 4: Record Resolution

After fixing, and only when the user agrees to record it:
```
axm_observe(type="custom", summary="Fixed: <error description>. Root cause: <cause>. Fix: <what was done>")
```

## Rules

- If the memory tools are not available in this session, say so in one sentence: the memory comes from the Axyome XM extension for VS Code, and the tools appear once it is installed and connected to this assistant. Do not guess past errors or their fixes.

## Example Error Investigation

```
User: "Getting SQLITE_BUSY error when running backfill"

Step 1: axm_find_similar_errors(errorText="SQLITE_BUSY")
  → Found 3 past occurrences

Step 2: axm_search_decisions(query="sqlite busy lock")
  → Decision: run DB scripts only with VS Code closed

Step 3: Resolution from memory:
  → "Close VS Code first, then run script"

Step 4: axm_observe(type="custom", summary="SQLITE_BUSY resolved by closing VS Code")
```
