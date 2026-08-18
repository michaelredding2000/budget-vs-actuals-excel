# Small Business Budget vs. Actuals Tracker — Excel Project

**Type:** Independent Portfolio Project
**Timeline:** January 2026 – February 2026
**Tools:** Microsoft Excel (Pivot Tables, Power Query, Conditional Formatting, Named Ranges)

---

## Project Overview

Built a fully functional 4-tab Excel budget tracking workbook from scratch for a fictional 12-employee marketing agency (Brightline Creative). The workbook allows non-technical users to log monthly transactions, auto-refresh category summaries, and monitor budget vs. actuals at a glance via an executive dashboard.

---

## Workbook Structure

| Tab | Name | Purpose |
|---|---|---|
| 1 | Transactions | Raw monthly expense log — 182 rows, 6 categories |
| 2 | Power Query | Auto-clean and categorize entries on refresh |
| 3 | Pivot Summary | Month-by-category breakdown via Pivot Table |
| 4 | Dashboard | Executive KPIs, variance flags, 12-month trend chart |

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

### Variance Formula
```
% Variance = (Actual - Budget) / Budget
```

### Conditional Formatting Rules
- Red — category exceeds budget by more than 10%
- Yellow — category within 5-10% of budget
- Green — category within 5% of budget

### Power Query Transform
- Trims whitespace from vendor names
- Standardizes category spellings
- Removes blank rows
- Auto-refreshes when new data added

---

## How to Reproduce

1. Open Excel and create a new workbook
2. Build the Transactions tab with columns: Date, Vendor, Category, Amount, Notes
3. Add 240 rows of sample data across 12 months and 6 categories
4. Connect Power Query to the Transactions tab with cleaning transforms
5. Build a Pivot Table summarizing by Month and Category
6. Create a Dashboard tab with variance formulas and conditional formatting
7. Add a 12-month line chart showing actuals vs. budget by category

---

## Files

| File | Description |
|---|---|
| budget_tracker.xlsx | The fully built Excel workbook |
| docs/user_guide.md | Step-by-step guide for non-technical users |

---

## Skills Demonstrated

- Excel Power Query (M language transforms)
- Pivot Tables and Pivot Charts
- Named Ranges for formula readability
- Conditional Formatting with formula-based rules
- Dashboard design for non-technical stakeholders
- End-user documentation
