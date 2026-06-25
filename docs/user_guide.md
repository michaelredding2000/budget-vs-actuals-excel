# User Guide — Small Business Budget vs. Actuals Tracker

**For:** Non-technical users
**Workbook:** budget_tracker.xlsx

---

## What This Workbook Does

This workbook tracks monthly business expenses against a pre-set budget. It auto-categorizes spending, highlights anything over budget in red, and shows a 12-month trend on the Dashboard tab.

---

## Tab Overview

### Tab 1: Transactions
Enter all expenses here. Each row is one transaction.

| Column | What to Enter | Example |
|---|---|---|
| Date | MM/DD/YYYY | 01/15/2026 |
| Vendor | Company paid | Adobe Inc. |
| Category | Pick from dropdown | Software & Subscriptions |
| Amount | Dollar amount | 599.88 |
| Notes | Optional | Annual renewal |

> Always pick Category from the dropdown — do not type it manually.

### Tab 2: Power Query
Auto-cleans your data on refresh. Do not edit this tab.

### Tab 3: Pivot Summary
Month-by-category breakdown. Updates automatically after refresh.

### Tab 4: Dashboard
- Total Actual Spend vs. Total Budget
- Variance per category (over/under)
- Color flags: red = over 10%, yellow = 5-10%, green = on track
- 12-month trend chart

---

## How to Add New Monthly Data

1. Click the Transactions tab
2. Scroll to the bottom of existing data
3. Enter each new expense in a new row
4. Click Data > Refresh All in the Excel ribbon
5. Check the Dashboard tab for updated results

---

## How to Refresh

- Windows: Data tab > Refresh All
- Mac: Data tab > Refresh All
- Shortcut: Ctrl+Alt+F5 (Windows) or Cmd+Option+F5 (Mac)

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Dashboard numbers did not update | Click Data > Refresh All again |
| Category not showing in Pivot | Use the dropdown, not manual typing |
| Power Query error on refresh | Do not rename or move the Transactions tab |

---

## Changing Budget Amounts

Go to the Dashboard tab and update the Budget column in the KPI table directly.
