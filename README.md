# 🏦 Bank Debit & Credit Transaction Dashboards

A single banking transaction dataset (**100,000+ records**), analyzed and visualized **three ways** — in **Excel**, **Tableau**, and **Power BI** — Bank transaction data analyzed across Excel, Tableau, and Power BI — tracking credit vs debit trends, branch and bank-wise performance, transaction activity patterns, and high-risk transaction flags to compare workflows across BI tools.

## 📊 The Dataset

Transaction-level data with fields like `Customer ID`, `Account Number`, `Transaction Date`, `Transaction Type` (Credit/Debit), `Amount`, `Balance`, `Branch`, `Transaction Method`, `Bank Name`, and a `High-Risk Transaction Flag`.

## 📈 KPIs Tracked (same across all 3 tools)

| KPI | What it measures |
|---|---|
| **Total Credit Amount** | Sum of all Credit transactions |
| **Total Debit Amount** | Sum of all Debit transactions |
| **Credit-to-Debit Ratio** | How deposits compare to withdrawals |
| **Net Transaction Amount** | Total Credit − Total Debit (net cash flow) |
| **Account Activity Ratio** | Transactions relative to account balance |
| **Transactions per Day/Week/Month** | Volume trends over time |
| **Total Transaction Amount by Branch** | Branch-wise performance comparison |

## 🔍 What the Data Shows

- **Nearly balanced cash flow**: Total Credits (₹12.76 Cr) vs Total Debits (₹12.73 Cr) — a net inflow of just **₹3.18 lakh**, with a Credit-to-Debit ratio of **~1.002**. The bank is essentially at equilibrium, not skewed toward deposits or withdrawals.
- **Volume is split almost evenly** between Credit (50,028) and Debit (49,972) transactions, and across all three transaction methods — Debit Card, Bank Transfer, and Credit Card each account for ~33% of activity.
- **Branch performance is tight**: transaction totals across all 6 branches sit within a narrow ₹1.2 Cr band (City Center Branch highest, North Branch lowest) — no single branch dominates.
- **Bank-wise totals are similarly even** across the 6 banks in the dataset (Kotak Mahindra highest, HDFC lowest), suggesting the dataset is evenly distributed by design rather than reflecting real-world market share.
- **High-risk transactions are rare but present**: ~2.06% of all transactions (2,060 of 100,000) are flagged high-risk — small enough to monitor via a KPI card rather than needing a dedicated alert system.
- **Transaction volume held steady month-over-month** (~8,500–9,300/month for Jan–Nov), with the visible drop in December caused by the dataset's date range ending early in the month, not a seasonal trend.

## 🗂️ Repository Contents

```
├── Debit_Credit_Dashboard.xlsx       # Excel workbook
├── Credit_and_Debit.twbx             # Tableau packaged workbook
├── Debit_and_Credit_Dashboard.pbix   # Power BI report
└── README.md
```

### 1️⃣ Excel — `Debit_Credit_Dashboard.xlsx`
Raw 100K-row transaction log broken down into multiple PivotTables (transaction method mix, bank-wise totals, branch-wise totals, monthly trend, high-risk transaction count) rolled up into a single `Dashboard` sheet. Focus: fast, formula-driven KPI checks.

### 2️⃣ Tableau — `Credit_and_Debit.twbx`
A Hyper-extract-backed workbook with dedicated worksheets for each KPI — *Total Credit Amount, Total Debit Amount, Credit to Debit Ratio, Net Transaction Amount, Account Activity Ratio, Transaction Per Month, Total Transaction Amount by Branch, Transaction Volume by Bank, Transaction Method Distribution, Transaction Growth,* and *Suspicious Transaction Frequency*. Focus: exploratory, drag-and-drop visual analysis.

### 3️⃣ Power BI — `Debit_and_Credit_Dashboard.pbix`
A multi-page report — **Brief, Top 5 Q, 6–9 Q, 10–12 Q, DASHBOARD, OverView** — with a proper data model, KPI cards, a monthly transaction column chart, branch and bank breakdowns, a transaction-method donut chart, a growth trend line, and a suspicious-activity trend. Focus: interactive, model-driven dashboarding with slicers.

## 🎯 Why this project

Same dataset, same KPI definitions, three different tools — built to compare workflows, formula/DAX approaches, and visual storytelling across the Excel / Tableau / Power BI ecosystem.

## 🛠️ How to open

| File | Requires |
|---|---|
| `.xlsx` | Microsoft Excel |
| `.twbx` | Tableau Desktop / Tableau Reader |
| `.pbix` | Power BI Desktop |

---
⭐ If you found this useful for comparing BI tools, consider starring the repo!
