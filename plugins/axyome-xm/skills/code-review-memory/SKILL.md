---
name: code-review-memory
description: 'Memory-augmented code review skill for axyome-xm. Use when reviewing code changes — reads the file history via axm_get_context_snapshot, past errors via axm_find_similar_errors and axm_get_error_forensics, and past decisions via axm_search_decisions to provide calibrated, evidence-based reviews using Axyome XM tools.'
---

# Memory-Augmented Code Review

Enhance code reviews with AI memory context — the file's history, past errors and past decisions.

## When to Use

- User asks for a code review
- PR review needed
- User asks "is this code good?" or "review this"

## Review Workflow

### Step 1: Gather Context

```
axm_get_context_snapshot(filePath="<file>", maxTokens=500)   # What happened in this file?
axm_get_error_forensics(hoursAgo=168)                         # Recent errors
axm_search_decisions(query="<module>")                        # Decisions that constrain this code
```

**If the tools are not available.** If tool search returns an error or no `axm_` tool, do not guess and do not search files instead: say in one line that the Axyome XM tools did not load in this chat. In VS Code, suggest asking `@xm <the question>`, which reads the same memory directly.

### Step 2: Check for Known Issues

For each significant code pattern in the review:
```
axm_find_similar_errors(errorText="<error or symptom>", limit=5)
axm_hybrid_search(query="<pattern>")
```

### Step 3: Optional, full toolset only

These tools are not listed by default. If they are not in your tool list, find them with `axm_list_available_tools`, or skip this step:
```
axm_get_file_hotspots(hoursAgo=168)
axm_get_antipattern_stats(hoursAgo=168)
axm_search_patterns(query="<module>")
```

### Step 4: Review with Memory Context

Provide a review that considers:

1. **Past errors**: Flag code that resembles something that failed before
2. **File history**: Note if the file changes often or had recent errors
3. **Decisions**: Point out code that contradicts a recorded decision
4. **Consistency**: Compare against established patterns in the codebase

### Step 5: Structured Output

```
📝 MEMORY-ENHANCED CODE REVIEW
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

📁 File history: [what memory shows]

🔍 ISSUES:

1. [Critical] <issue with reference to a past error or decision>
   History: "This caused [past incident] on [date]"

2. [Warning] <potential issue>

3. [Suggestion] <improvement>

✅ GOOD PRACTICES:
   [code that follows established patterns]
```

### Step 6: Record Review

Only when the user asks to record it:
```
axm_observe(type="custom", summary="Code review for [file]: [key findings]")
```

## Rules

- If the memory tools are not available in this session, say so in one sentence: the memory comes from the Axyome XM extension for VS Code, and the tools appear once it is installed and connected to this assistant. Do not guess the file's history, past errors or past decisions.
