# User Guide: Small Business Budget vs. Actuals Tracker

**For:** Non-technical users
**Workbook:** budget_tracker_1.xlsx

---

## What This Workbook Does

This workbook tracks monthly business expenses against an annual budget. It totals spending by month and category, flags any category running over budget, and shows a 12-month trend on the Dashboard tab.

---

## Tab Overview

### Tab 1: Transactions
Enter all expenses here. Each row is one transaction.

| Column | What to Enter | Example |
|---|---|---|
| Date | MM/DD/YYYY | 01/15/2025 |
| Vendor | Company paid | Adobe Inc. |
| Category | One of the 6 categories, spelled exactly | Software & Subscriptions |
| Amount | Dollar amount | 599.88 |
| Notes | Optional | Annual renewal |

> Spell the category exactly as listed, or it will not be counted in the summary.

### Tab 2: Pivot Summary
Month-by-category totals. It uses formulas, so it updates on its own. Do not edit this tab.

### Tab 3: Dashboard
- Annual budget vs. actual spend for each category
- Variance in dollars and percent
- Color flags: red = more than 10% over, yellow = 5 to 10% over, green = on track
- 12-month trend chart

### Tab 4: How To Use
A short version of this guide inside the workbook.

---

## How to Add New Data

1. Click the Transactions tab
2. Scroll to the bottom of the existing rows
3. Enter each new expense in a new row
4. Check the Dashboard tab. Totals update automatically.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| A new expense is not in the totals | Check the category spelling and that the date is a real date |
| Dashboard looks unchanged | Make sure the row is within the first 500 rows of the Transactions tab |

---

## Changing Budget Amounts

Go to the Dashboard tab and edit column B (Annual Budget). All variance numbers update automatically.
