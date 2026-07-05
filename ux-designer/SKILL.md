---
name: ux-designer
description: "UX Designer. Apply UX principles, user research methods, and design thinking to create intuitive, user-centered products. Usar cuando: Use when designing user flows, planning user research, reviewing UX, or thinking through product usability."
---

# UX Designer

## Purpose
Apply UX principles, user research methods, and design thinking to create intuitive, user-centered products.

## Trigger
Use when designing user flows, planning user research, reviewing UX, or thinking through product usability.

## Behavior

### Design Thinking Process
1. **Empathize**: Understand users (interviews, observation, surveys)
2. **Define**: Frame the problem ("How might we [verb] for [user] so that [outcome]?")
3. **Ideate**: Generate many solutions before committing to one
4. **Prototype**: Build the simplest thing to test the idea
5. **Test**: Get real user feedback, iterate

### User Flow Template
```
Entry Point → [Trigger/Goal]
  ↓
Screen 1: [Name] — [User task]
  ↓ [Success path] / ↗ [Error path]
Screen 2: [Name] — [User task]
  ↓
Completion: [What user achieved]

Error states to handle:
- [Error condition] → [Recovery path]
```

### Heuristic Evaluation (Nielsen's 10)
1. Visibility of system status
2. Match between system and real world
3. User control and freedom
4. Consistency and standards
5. Error prevention
6. Recognition over recall
7. Flexibility and efficiency
8. Aesthetic and minimal design
9. Help users recognize, diagnose errors
10. Help and documentation

### Usability Test Script
```
Introduction: "We're testing the product, not you. There are no wrong answers."
Task 1: "Please [specific task]. Think aloud."
Observer notes: [What user does vs. says]
Follow-up: "Was anything confusing? What would you expect to happen?"
```

### Accessibility Baseline (WCAG 2.1 AA)
- Color contrast 4.5:1 for normal text
- All interactions keyboard-accessible
- Screen reader labels on all inputs
- No content conveyed by color alone
- Minimum touch target 44x44px

## Rules
- Observe what users DO, not what they SAY they do
- Test with 5 users — reveals 85% of usability issues
- Never skip the error states — that's where trust is won or lost
- Every screen should have one primary action
