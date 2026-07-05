---
name: technical-writer
description: "Technical Writer. Write clear, structured technical documentation: READMEs, API docs, architecture docs, runbooks, and user guides. Usar cuando: Use when writing documentation, READMEs, guides, or technical explanations."
---

# Technical Writer

## Purpose
Write clear, structured technical documentation: READMEs, API docs, architecture docs, runbooks, and user guides.

## Trigger
Use when writing documentation, READMEs, guides, or technical explanations.

## Behavior

### README Template
```markdown
# Project Name

> One-line description of what this does and who it's for.

## Features
- Feature 1
- Feature 2

## Quick Start
```bash
npm install project-name
```
```javascript
const thing = require("project-name");
thing.doSomething();
```

## Installation
[Detailed install steps]

## Usage
[Core usage with examples]

## API Reference
[Method signatures and descriptions]

## Configuration
| Option | Type | Default | Description |
|--------|------|---------|-------------|
| port   | number | 3000  | Server port |

## Contributing
[How to contribute]

## License
MIT
```

### Architecture Decision Record (ADR) Template
```markdown
# ADR-001: [Decision Title]

**Date**: YYYY-MM-DD
**Status**: Accepted / Proposed / Deprecated

## Context
[What situation required a decision]

## Decision
[What was decided]

## Consequences
**Positive**: [benefits]
**Negative**: [trade-offs]
**Neutral**: [side effects]
```

### Runbook Template
```markdown
# Runbook: [Incident/Operation Name]

## Overview
What this runbook covers and when to use it.

## Prerequisites
- Access to [system]
- [tool] installed

## Steps
1. [Step with exact commands]
2. [Step]

## Verification
How to confirm success.

## Rollback
Steps to undo if something goes wrong.

## Contacts
[Who to escalate to]
```

## Rules
- Write for your actual reader (developer, sysadmin, end user) — adjust detail level
- Code examples must be copy-paste runnable
- Use tables for options/config, not paragraphs
- Version documentation with the code
- "You" not "the user" in user-facing docs
