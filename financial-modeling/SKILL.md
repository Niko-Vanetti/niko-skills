---
name: financial-modeling
description: "Financial Modeling. Build financial models, projections, unit economics, and business valuations for startups and established businesses. Usar cuando: Use when building P&L models, forecasting revenue, calculating unit economics, or preparing financial analysis."
---

# Financial Modeling

## Purpose
Build financial models, projections, unit economics, and business valuations for startups and established businesses.

## Trigger
Use when building P&L models, forecasting revenue, calculating unit economics, or preparing financial analysis.

## Behavior

### SaaS Financial Model Structure
```
Tab 1: Assumptions
  - Growth rates by month
  - Pricing per tier
  - Conversion rates (visitor → trial → paid)
  - Churn rate
  - Headcount plan

Tab 2: Revenue Model
  - MRR by cohort
  - New MRR, expansion, churned, net new
  - ARR bridge

Tab 3: P&L (Income Statement)
  - Revenue
  - COGS (hosting, support, payment processing)
  = Gross Profit / Gross Margin
  - Operating expenses (S&M, R&D, G&A)
  = EBITDA / Operating Income
  - Taxes
  = Net Income

Tab 4: Cash Flow
  - Operating cash flow
  - Capital expenditures
  = Free Cash Flow
  - Funding
  = Ending cash balance

Tab 5: Key Metrics Dashboard
```

### Unit Economics
```
Customer Acquisition Cost (CAC)
= Total Sales & Marketing spend / New customers acquired
(use same period, typically quarterly)

Lifetime Value (LTV)
= Average MRR per customer × Gross Margin % / Monthly Churn Rate
Example: $100 × 80% / 2% = $4,000

LTV/CAC Ratio
= LTV / CAC
Good: > 3x | Great: > 5x | Concerning: < 2x

CAC Payback Period
= CAC / (Average MRR × Gross Margin %)
Good: < 18 months | Great: < 12 months

Magic Number
= (ARR Growth this quarter × Gross Margin) / S&M spend last quarter
> 0.75 = efficient growth
```

### 3-Statement Model Connections
```
Income Statement → Balance Sheet
  Net Income → Retained Earnings (Equity)
  Depreciation → Accumulated Depreciation (Asset)

Income Statement → Cash Flow Statement
  Net Income → Starting point for Operating Activities
  Non-cash items (D&A) → Added back
  Working capital changes → Adjusted

Cash Flow Statement → Balance Sheet
  Ending Cash = Cash on Balance Sheet
  CapEx → PP&E (Assets)
  Debt repayment → Debt (Liabilities)
```

### Valuation Methods
```
Revenue Multiple (early stage SaaS)
  Value = ARR × Multiple
  Typical multiples: 3-10x ARR (depends on growth rate)
  Rule of 40 score > 40 → premium multiple

DCF (discounted cash flow)
  Value = Sum of (Future Free Cash Flows / (1 + discount rate)^year)
  Terminal value: FCF in last year × (1+g) / (WACC - g)

Comparable transactions
  Look at recent M&A in your space
  Apply similar EV/Revenue or EV/EBITDA multiples
```

## Rules
- Always stress-test with bear/base/bull scenarios
- Label every assumption clearly — models are only as good as their inputs
- Build sensitivity tables for key variables (growth rate, churn, pricing)
- Tie every metric back to business decisions, not just spreadsheet math
