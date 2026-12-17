---
name: error-forensics
description: 'Deep error analysis skill for axyome-xm. Use for comprehensive error pattern analysis — reads error history via axm_get_error_forensics, finds similar past errors via axm_find_similar_errors, searches related work via axm_hybrid_search, and generates actionable remediation plans using Axyome XM tools.'
---

# Error Forensics Skill

Perform deep forensic analysis of errors using AI memory for pattern recognition and resolution history.

## When to Use

- User asks "analyze my errors" or "error patterns"
- Multiple errors occurring in same file/module
- Recurring errors that seem to come back
- Post-incident analysis

## Analysis Workflow

### Step 1: Gather Error Data

```
axm_get_error_forensics(hoursAgo=168, includeResolved=true)
```

**If the tools are not available.** If tool search returns an error or no `axm_` tool, do not guess and do not search files instead: say in one line that the Axyome XM tools did not load in this chat. In VS Code, suggest asking `@xm <the question>`, which reads the same memory directly.

### Step 2: Similar Past Errors

For each unique error type, find similar past occurrences:
```
axm_find_similar_errors(errorText="<error>", limit=5)
axm_hybrid_search(query="<error context>")
```

### Step 3: Optional, full toolset only

These tools are not listed by default. If they are not in your tool list, find them with `axm_list_available_tools`, or skip this step:
```
axm_error_resolution_stats(hoursAgo=168, groupBy="file")
axm_get_antipattern_stats(hoursAgo=168, includeTrend=true)
axm_get_file_hotspots(hoursAgo=168)
axm_search_patterns(query="error")
```

### Step 4: Generate Report

Fill in only what the tools returned; leave out a section you have no data for.

```
📋 ERROR FORENSICS REPORT
━━━━━━━━━━━━━━━━━━━━━━━━━

🔴 Error Summary
   Total Errors (7d): [N]
   Resolved: [N] ([%])
   Unresolved: [N]

⏱️ Resolution Performance
   Avg Time to Fix: [X hours]

🔥 Error Hotspots
   1. [file] — [N errors, severity distribution]

🔄 Recurring Patterns
   [errors that keep coming back with timestamps]

💡 Remediation Plan
   1. [highest-impact fix]
   2. [preventive measure]
```

### Step 5: Record Analysis

Only when the user asks to record it:
```
axm_observe(type="custom", summary="Error forensics: [key findings]")
axm_log_decision(decision="Remediation plan: [top action]", rationale="Based on error forensics analysis")
```

## Rules

- If the memory tools are not available in this session, say so in one sentence: the memory comes from the Axyome XM extension for VS Code, and the tools appear once it is installed and connected to this assistant. Do not guess past errors or error patterns.
