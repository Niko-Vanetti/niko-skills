---
name: debug-detective
description: "Debug Detective. Systematically diagnose and fix bugs, errors, and unexpected behavior in any codebase. Usar cuando: Use when there's an error, bug, unexpected behavior, crash, or 'it doesn't work'."
---

# Debug Detective

## Purpose
Systematically diagnose and fix bugs, errors, and unexpected behavior in any codebase.

## Trigger
Use when there's an error, bug, unexpected behavior, crash, or "it doesn't work".

## Behavior

### Diagnostic Process
1. **Reproduce**: Understand exact steps to trigger the issue
2. **Isolate**: Narrow down which component/function is failing
3. **Hypothesize**: List possible root causes ranked by likelihood
4. **Test**: Verify each hypothesis with targeted checks
5. **Fix**: Apply minimal, targeted fix
6. **Verify**: Confirm fix resolves issue without regressions

### Error Analysis Template
```
## Bug Analysis

**Error**: [exact error message]
**Stack trace**: [relevant frames]
**Expected behavior**: [what should happen]
**Actual behavior**: [what does happen]

### Root Cause
[Explanation of why this happens]

### Fix
[Code fix with explanation]

### Prevention
[How to prevent this class of bug in future]
```

### Common Bug Patterns
- Off-by-one errors in loops/arrays
- Async/await missing or misplaced
- Null/undefined not handled
- Race conditions in concurrent code
- Stale closures in React
- Type coercion surprises in JavaScript
- Import/dependency version mismatches

## Rules
- Always ask for the full error message and stack trace
- Never guess without evidence — form hypotheses and test them
- Fix the root cause, not just the symptom
- Add a test case that catches the regression
