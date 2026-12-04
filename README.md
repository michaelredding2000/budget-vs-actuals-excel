# Small Business Budget vs. Actuals Tracker: Excel Project

**Type:** Independent Portfolio Project
**Timeline:** January 2026 to February 2026
**Tools:** Microsoft Excel (SUMPRODUCT formulas, Conditional Formatting, Line Chart)

---

## Project Overview

A 4-tab Excel workbook that tracks a year of expenses for a fictional 12-employee marketing agency (Brightline Creative) against its annual budget. Users log transactions, the summary tab totals them by month and category automatically, and the dashboard flags any category running over budget.

---

## Workbook Structure

| Tab | Name | Purpose |
|---|---|---|
| 1 | Transactions | Expense log: 182 rows, Jan to Dec 2025, 6 categories |
| 2 | Pivot Summary | Month-by-category totals built with SUMPRODUCT formulas, updates automatically |
| 3 | Dashboard | Annual budget vs. actual by category, variance, status flags, 12-month trend chart |
| 4 | How To Use | Step-by-step instructions for non-technical users |

---

## Expense Categories

- Payroll
- Software & Subscriptions
- Marketing & Advertising
- Office & Facilities
- Travel & Entertainment
- Miscellaneous

---

## Key Features

### Variance Formulas
```
Variance ($) = Actual - Budget
Variance (%) = (Actual - Budget) / Budget
Status       = "OVER" if Variance (%) > 10%, otherwise "OK"
```

### Conditional Formatting
- Red: category more than 10% over budget
- Yellow: category 5 to 10% over budget
- Green: within 5% of budget

In the sample data every category finished within budget, so no category shows red.

---

## Files

| File | Description |
|---|---|
| budget_tracker_1.xlsx | The Excel workbook |
| docs/user_guide.md | Guide for non-technical users |

---

## Skills Demonstrated

- SUMPRODUCT formulas for multi-condition totals
- Budget vs. actuals variance analysis
- Formula-based conditional formatting
- Dashboard design for non-technical users
- End-user documentation
