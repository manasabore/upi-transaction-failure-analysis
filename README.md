# UPI Transaction Failure Analysis (2024)

Excel and Power BI analysis of 250,000 synthetic UPI transactions.

![Dashboard](upi_dashboard.png)

## Key findings
- Overall failure rate: **4.95%** (12,376 failed transactions)
- By bank: 4.82% (HDFC) to 5.10% (Yes Bank)
- By hour: 4.54% (hour 5) to 5.40% (hour 6)
- By network: 4.86% (5G, WiFi) to 5.22% (3G)

## Conclusion
Failure rates stay close to 5% across bank, hour and network. These charts show only small differences, so none of these factors clearly explains failures.

## Steps
1. Checked status values and duplicate transaction IDs
2. Explored failure rates with Excel PivotTables
3. Built a Power BI dashboard with a DAX failure rate measure

## Dataset
Synthetic "UPI Transactions 2024" dataset from Kaggle. It does not represent real bank performance. The data files are too large to include here.
