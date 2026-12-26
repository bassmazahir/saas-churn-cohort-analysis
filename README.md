# SaaS Churn & Cohort Retention Analysis

Monthly cohort retention, churn risk, and lost MRR analysis built in Google Colab with Python, pandas, SQLite, and matplotlib.

## What it does
- Generates synthetic 2026 subscription data across 6 monthly signup cohorts (2026-01 to 2026-06), 3 plans (Starter, Pro, Team), acquisition channels, and support ticket counts.
- Loads normalized users and monthly_activity tables into SQLite.
- Runs CTE-based SQL queries to calculate monthly cohort retention rates, churn rates, and lost MRR segmented by plan and support ticket bucket (0-2 tickets vs. 3+ tickets).
- Pivots the retention table in pandas and plots a cohort heatmap with matplotlib.

## Key Findings
- Cohort decay: The 2026-01 cohort starts at 100% in M0, drops to 76% in M1, and reaches 14% by M11.
- High ticket volume signal: Both Starter and Team segments with 3+ tickets reach 100.0% churn rate in this sample (456.0 and 1032.0 lost MRR, respectively).
- Stronger early retention: The 2026-04 cohort holds 84% retention at M1, the highest first-month retention across the 6 cohorts.

## Run
Open saas_churn_cohort_analysis.ipynb in Google Colab and run the cell.
