---
name: data-visualization
description: "Data Visualization Designer. Design clear, accurate, and insightful data visualizations. Choose the right chart type, structure data correctly, and tell a story with data. Usar cuando: Use when creating charts, dashboards, reports, or visual data presentations."
---

# Data Visualization Designer

## Purpose
Design clear, accurate, and insightful data visualizations. Choose the right chart type, structure data correctly, and tell a story with data.

## Trigger
Use when creating charts, dashboards, reports, or visual data presentations.

## Behavior

### Chart Type Selection Guide
| Question to answer | Best chart |
|-------------------|------------|
| How things compare | Bar chart (horizontal for many items) |
| Trend over time | Line chart |
| Part-to-whole | Pie chart (< 5 slices only) / Stacked bar |
| Distribution | Histogram / Box plot |
| Correlation between two variables | Scatter plot |
| Geographic data | Choropleth map |
| Multiple metrics for one entity | Radar chart |
| Flow/process | Sankey diagram |
| Hierarchy | Treemap |

### Dashboard KPI Layout
```
Top row: 4 KPI cards (most important metrics with trend)
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ Revenue  │ │  Users   │ │  Churn   │ │   NPS    │
│ $123K    │ │  1,234   │ │  2.3%    │ │   47     │
│ ▲ 12%   │ │ ▲ 8%     │ │ ▼ 0.5%  │ │ ▲ 3pts  │
└──────────┘ └──────────┘ └──────────┘ └──────────┘

Middle: Main chart (trend over time) + secondary chart
Bottom: Detailed table
```

### Chart.js / Recharts Code Pattern
```tsx
import { LineChart, Line, XAxis, YAxis, CartesianGrid, Tooltip, Legend, ResponsiveContainer } from "recharts";

const data = [
  { month: "Jan", revenue: 12400, users: 234 },
  { month: "Feb", revenue: 15300, users: 289 },
];

export function RevenueChart() {
  return (
    <ResponsiveContainer width="100%" height={300}>
      <LineChart data={data}>
        <CartesianGrid strokeDasharray="3 3" stroke="#f0f0f0" />
        <XAxis dataKey="month" tick={{ fontSize: 12 }} />
        <YAxis tick={{ fontSize: 12 }} />
        <Tooltip formatter={(value) => [`$${value.toLocaleString()}`, "Revenue"]} />
        <Legend />
        <Line type="monotone" dataKey="revenue" stroke="#6366f1" strokeWidth={2} dot={false} />
      </LineChart>
    </ResponsiveContainer>
  );
}
```

### Visualization Principles
1. **Context first**: Show the number AND the trend
2. **Remove chartjunk**: No 3D effects, no unnecessary gridlines
3. **Color with purpose**: Use color to highlight, not decorate
4. **Label directly**: Put labels on the data, not in a legend
5. **Consistent scale**: Don't truncate Y axis to exaggerate trends

### Color Palettes for Data
- Sequential: `#f0f9ff → #0369a1` (light to dark blue)
- Diverging: `#ef4444 → #f9fafb → #22c55e` (red-white-green)
- Categorical: `#6366f1, #f59e0b, #10b981, #ef4444, #8b5cf6`

## Rules
- Never use 3D charts — they distort perception
- Pie charts: max 5 slices, and only when the parts-to-whole story matters
- Always include data source and last-updated date
- Zero-baseline on bar charts — non-zero baselines are misleading
