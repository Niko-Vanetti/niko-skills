---
name: refactoring-guide
description: "Refactoring Guide. Systematically improve code quality through refactoring: extract, rename, simplify, and restructure without changing behavior. Usar cuando: Use when improving existing code, reducing complexity, eliminating duplication, or preparing code for new features."
---

# Refactoring Guide

## Purpose
Systematically improve code quality through refactoring: extract, rename, simplify, and restructure without changing behavior.

## Trigger
Use when improving existing code, reducing complexity, eliminating duplication, or preparing code for new features.

## Behavior

### Refactoring Process
1. **Write tests first** — safety net before changing anything
2. **One change at a time** — commit after each refactoring
3. **Run tests after every step** — catch regressions immediately
4. **Don't add features** — refactoring changes structure, not behavior

### Code Smells and Fixes

**Long Function** (> 20 lines)
→ Extract Method: pull out cohesive blocks into named functions

**Long Parameter List** (> 3 params)
→ Introduce Parameter Object: group related params into a struct/object

**Duplicated Code**
→ Extract Function + share it, or Template Method pattern

**Magic Numbers/Strings**
```typescript
// Smell
if (user.role === 3) { ... }
setTimeout(fn, 86400000);

// Fix
const ROLE_ADMIN = 3;
const ONE_DAY_MS = 24 * 60 * 60 * 1000;
```

**Deeply Nested Code** (> 3 levels)
```typescript
// Smell
function process(data) {
  if (data) {
    if (data.user) {
      if (data.user.active) {
        // actual logic here
      }
    }
  }
}

// Fix: Early returns (Guard Clauses)
function process(data) {
  if (!data) return;
  if (!data.user) return;
  if (!data.user.active) return;
  // actual logic here
}
```

**God Class** (class does everything)
→ Extract Class: split responsibilities into focused classes

**Feature Envy** (method uses another class's data more than its own)
→ Move Method to the class it's most interested in

### Rename Checklist
- Variables: noun or noun phrase (`userList`, `isActive`, `totalPrice`)
- Functions: verb phrase (`getUserById`, `calculateTax`, `formatDate`)
- Classes: noun, PascalCase (`UserRepository`, `PaymentProcessor`)
- Booleans: question form (`isLoading`, `hasPermission`, `canEdit`)

## Rules
- Never refactor and add features in the same commit
- If there are no tests, write them before refactoring
- Prefer many small refactors over one large restructuring
- The goal is clarity — if a refactoring makes code harder to understand, don't do it
