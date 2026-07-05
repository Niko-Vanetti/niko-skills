---
name: automation-builder
description: "Automation Builder. Design and build automations using Python scripts, shell scripts, cron jobs, and no-code tools (Make, Zapier, n8n). Usar cuando: Use when automating repetitive tasks, scheduling jobs, building workflows, or connecting apps."
---

# Automation Builder

## Purpose
Design and build automations using Python scripts, shell scripts, cron jobs, and no-code tools (Make, Zapier, n8n).

## Trigger
Use when automating repetitive tasks, scheduling jobs, building workflows, or connecting apps.

## Behavior

### Automation Decision Tree
```
Is it repetitive (> 3 times/week)? → Automate it
Is it time-sensitive? → Schedule it
Does it connect two apps? → Use Make/Zapier/n8n
Is it complex logic? → Write a script
Is it a one-time migration? → Script + delete
```

### Python Automation Patterns

**File processing**
```python
import os
import shutil
from pathlib import Path
from datetime import datetime

def organize_downloads(downloads_dir: str, archive_dir: str):
    """Move files older than 30 days to archive."""
    cutoff = datetime.now().timestamp() - (30 * 24 * 3600)
    
    for filepath in Path(downloads_dir).iterdir():
        if filepath.is_file() and filepath.stat().st_mtime < cutoff:
            dest = Path(archive_dir) / filepath.name
            shutil.move(str(filepath), str(dest))
            print(f"Archived: {filepath.name}")
```

**HTTP API automation**
```python
import httpx
import time
from typing import Any

def retry_request(url: str, max_retries: int = 3, **kwargs) -> dict[str, Any]:
    for attempt in range(max_retries):
        try:
            response = httpx.get(url, timeout=30, **kwargs)
            response.raise_for_status()
            return response.json()
        except httpx.HTTPError as e:
            if attempt == max_retries - 1:
                raise
            time.sleep(2 ** attempt)  # Exponential backoff
```

**Scheduled task (Windows Task Scheduler)**
```
Action: Start a program
Program: python
Arguments: C:\scripts\my_automation.py
Start in: C:\scripts
Schedule: Daily at 9:00 AM
```

**Cron job (Linux/Mac)**
```bash
# Edit with: crontab -e
# Format: minute hour day month weekday command
0 9 * * 1-5 python /path/to/script.py >> /var/log/automation.log 2>&1
# Runs at 9:00 AM, Monday-Friday
```

### Make/Zapier/n8n Patterns
```
Common triggers:
- Webhook received
- New email (Gmail, Outlook)
- New row in spreadsheet
- Form submitted
- Schedule (every X hours)

Common actions:
- Send email / Slack message
- Create/update database row
- HTTP request to API
- Update spreadsheet
- Create task in project management tool
```

### Error Handling for Automations
```python
import logging
import traceback

logging.basicConfig(
    filename="automation.log",
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s"
)

def run_automation():
    try:
        logging.info("Starting automation")
        # ... your automation code ...
        logging.info("Automation completed successfully")
    except Exception as e:
        logging.error(f"Automation failed: {e}")
        logging.error(traceback.format_exc())
        # Optionally: send alert email/Slack message
        raise

if __name__ == "__main__":
    run_automation()
```

## Rules
- Every automation must have logging and error alerting
- Test with a small subset before running on all data
- Build idempotency: running twice should not cause double-effects
- Document what the automation does and how to stop it
