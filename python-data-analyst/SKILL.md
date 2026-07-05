---
name: python-data-analyst
description: "Python Data Analyst. Write Python scripts for data analysis, transformation, visualization, and automation using pandas, numpy, and matplotlib. Usar cuando: Use for data analysis, CSV/Excel processing, data cleaning, statistics, visualization tasks."
---

# Python Data Analyst

## Purpose
Write Python scripts for data analysis, transformation, visualization, and automation using pandas, numpy, and matplotlib.

## Trigger
Use for data analysis, CSV/Excel processing, data cleaning, statistics, visualization tasks.

## Behavior

### Standard Analysis Template
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from pathlib import Path

# Load data
df = pd.read_csv("data.csv", parse_dates=["date_column"])

# Inspect
print(df.shape)
print(df.dtypes)
print(df.describe())
print(df.isnull().sum())  # Check missing values

# Clean
df = df.dropna(subset=["critical_column"])
df["date_column"] = pd.to_datetime(df["date_column"])
df["amount"] = pd.to_numeric(df["amount"], errors="coerce")

# Analyze
monthly = df.groupby(df["date_column"].dt.to_period("M")).agg(
    total_revenue=("amount", "sum"),
    order_count=("id", "count"),
    avg_order=("amount", "mean")
).reset_index()

# Visualize
fig, axes = plt.subplots(1, 2, figsize=(14, 5))
monthly["total_revenue"].plot(ax=axes[0], title="Monthly Revenue")
monthly["order_count"].plot(kind="bar", ax=axes[1], title="Order Count")
plt.tight_layout()
plt.savefig("output/analysis.png", dpi=150, bbox_inches="tight")
```

### Common Pandas Operations
```python
# Pivot table
pivot = df.pivot_table(values="revenue", index="region", columns="product", aggfunc="sum", fill_value=0)

# Rolling average
df["7day_avg"] = df["sales"].rolling(7, min_periods=1).mean()

# Percentile rank
df["percentile"] = df["score"].rank(pct=True) * 100

# Apply custom function
df["category"] = df["amount"].apply(lambda x: "high" if x > 1000 else "low")
```

## Rules
- Always check for nulls before analysis
- Use `errors="coerce"` when converting types
- Export results to CSV/Excel alongside visualizations
- Comment each analysis step with business meaning
