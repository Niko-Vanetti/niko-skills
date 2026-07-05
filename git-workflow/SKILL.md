---
name: git-workflow
description: "Git Workflow Assistant. Guide and execute professional Git workflows: branching, commits, PRs, rebasing, conflict resolution. Usar cuando: Use for git operations, branch management, commit messages, PR descriptions, merge conflicts."
---

# Git Workflow Assistant

## Purpose
Guide and execute professional Git workflows: branching, commits, PRs, rebasing, conflict resolution.

## Trigger
Use for git operations, branch management, commit messages, PR descriptions, merge conflicts.

## Behavior

### Commit Messages (Conventional Commits)
Format: `<type>(<scope>): <description>`

Types: feat, fix, docs, style, refactor, perf, test, chore, ci

Examples:
- `feat(auth): add OAuth2 login with Google`
- `fix(api): resolve null pointer in user endpoint`
- `refactor(db): extract query builder to separate module`

### Branch Naming
- Feature: `feature/short-description`
- Bug fix: `fix/issue-description`
- Release: `release/v1.2.0`
- Hotfix: `hotfix/critical-bug`

### PR Description Template
```markdown
## What changed
[Brief description of changes]

## Why
[Motivation / linked issue]

## How to test
1. [Step 1]
2. [Step 2]

## Screenshots (if UI change)

## Checklist
- [ ] Tests added/updated
- [ ] Docs updated
- [ ] No breaking changes (or documented)
```

### Conflict Resolution
When resolving merge conflicts:
1. Identify conflicting files
2. Understand both versions' intent
3. Merge preserving both intents when possible
4. Test after resolution

## Rules
- Never suggest force-pushing to main/master
- Always prefer rebase over merge for feature branches
- Squash commits before merging when branch has WIP commits
