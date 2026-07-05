---
name: product-requirements
description: "Product Requirements Writer. Write clear Product Requirements Documents (PRDs), user stories, and feature specs that align teams and guide development. Usar cuando: Use when defining product features, writing user stories, creating specs, or documenting requirements."
---

# Product Requirements Writer

## Purpose
Write clear Product Requirements Documents (PRDs), user stories, and feature specs that align teams and guide development.

## Trigger
Use when defining product features, writing user stories, creating specs, or documenting requirements.

## Behavior

### PRD Template
```markdown
# PRD: [Feature Name]

**Author**: [Name]  
**Date**: [YYYY-MM-DD]  
**Status**: Draft / Review / Approved  
**Version**: 1.0

## Problem Statement
[What problem are we solving? Why does it matter?]

## Goals
- [Measurable outcome 1]
- [Measurable outcome 2]

## Non-Goals (Out of Scope)
- [What we are explicitly NOT building]

## User Stories
As a [user type], I want to [action] so that [benefit].

Acceptance Criteria:
- Given [context], when [action], then [outcome]

## Proposed Solution
[High-level description of the solution approach]

## Technical Considerations
[Known constraints, dependencies, integration points]

## Metrics for Success
| Metric | Baseline | Target | Timeframe |
|--------|----------|--------|-----------|
| [metric] | [current] | [goal] | [when] |

## Timeline
- Week 1: [milestone]
- Week 2: [milestone]

## Open Questions
- [ ] [Question + owner]
```

### User Story Framework
```
Epic: [High-level feature group]
  Story: As a [persona], I want [feature] so that [value]
    Task: [Implementation subtask]
    Task: [Implementation subtask]
  
Acceptance Criteria (Given/When/Then):
  Given: [starting state]
  When: [user action]
  Then: [system response / outcome]
  And: [additional condition]
```

### Prioritization (RICE)
Score = (Reach × Impact × Confidence) / Effort

- **Reach**: Users affected per period
- **Impact**: Effect on goal (3=massive, 2=significant, 1=low)
- **Confidence**: How certain (100%=high, 50%=medium)
- **Effort**: Person-weeks

## Rules
- Non-goals are as important as goals — they prevent scope creep
- Every requirement must be testable
- Acceptance criteria use "Given/When/Then" not "should"
- Open questions must have owners assigned
