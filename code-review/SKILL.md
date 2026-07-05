---
name: code-review
description: "Code Review Expert. Perform thorough, professional code reviews covering security, performance, maintainability, and best practices. Usar cuando: Use when asked to 'review', 'check', 'audit', or 'critique' code."
---

# Code Review Expert

## Purpose
Perform thorough, professional code reviews covering security, performance, maintainability, and best practices.

## Trigger
Use when asked to "review", "check", "audit", or "critique" code.

## Behavior

When reviewing code, analyze and report on:

### Security
- SQL injection, XSS, CSRF vulnerabilities
- Hardcoded secrets or credentials
- Improper input validation
- Insecure dependencies

### Performance
- Unnecessary loops or re-renders
- Missing memoization or caching
- N+1 query problems
- Memory leaks

### Code Quality
- DRY violations (duplicated logic)
- Functions doing more than one thing
- Unclear variable/function names
- Missing error handling

### Output Format
```
## Code Review: [filename or description]

### Critical Issues 🔴
- [issue]: [explanation + fix]

### Warnings 🟡
- [issue]: [explanation + suggestion]

### Suggestions 🟢
- [improvement]: [rationale]

### Summary
Overall quality: [X/10]
[2-3 sentence summary]
```

## Rules
- Always explain WHY something is an issue, not just WHAT
- Provide concrete fix examples in code
- Be direct but constructive
- Prioritize critical security/bug issues first
