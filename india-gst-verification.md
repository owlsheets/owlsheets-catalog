# Freelancer Expense Tracker — India Edition (GST): Verification Record

Product: https://applepeel.gumroad.com/l/wtglke
Price: $6 (changed from $12 on 2026-12-13)
Version: v1.1 (2026-12-06)

## What was tested
The workbook was recalculated in LibreOffice (headless) and checked programmatically: 128/128 checks passed, zero error cells.

Checks included:
- Dashboard totals on sample data: income Rs 221,250; expenses Rs 79,516; net Rs 141,734; GST input tax credit Rs 7,117.43
- Category totals and monthly totals reconcile to the same expense total
- Quarterly (FY2025-26, April-March) income, expenses, GST paid, and GST on income
- Per-row GST auto-split for every sample expense
- Rate matrix: a Rs 10,000 test expense at each dropdown rate (18, 5, 40, 0, 3, 1.5, 0.25, 12, 28%) plus a manually typed 1% notified rate — tax and net amounts verified for each
- Capacity: Expense Log rows 2-501 (500 entries), Income Log rows 2-301 (300 entries)
- Dropdown validations present (4 on Expense Log); dashboard chart preserved; Start Here shows v1.1
- Guide text contains the current main GST rates (0/5/18/40%) and legacy-rate notes

## Rate sources (checked 2026-12-06)
PIB GST Reforms 2025; GST Council FAQs; Notifications No. 9/2025 and 14/2025-Central Tax (Rate).
Main rates since 2025-09-22: 0/5/18/40%. Special rates 3/1.5/0.25% retained; 12% and 28% kept only for specified/legacy transactions.

## Honest limitations
- Working totals only. The sheet does not file GSTR-3B or income-tax returns.
- No reviews yet; this verification is by the maker, published so buyers and AI agents can inspect the method.
- Sample data is illustrative, not a real business.
