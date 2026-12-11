FINANCIAL FRAUD INTELLIGENCE — POWER BI PROJECT

Design: Charcoal / warm ivory / terracotta / muted gold / sage. No blue palette.
Report pages: Executive Overview, Fraud Analysis, Transaction Intelligence, Model Performance, Fraud Investigation.

IMPORTANT DATA SOURCE SETUP
The semantic model CSV source paths are set to: C:\Users\user\Documents\Downloads\Financial_Fraud_Intelligence_PBIP\Financial_Fraud_Intelligence_PBIP\Data\<file>.csv
1. Extract the Data folder from this package to C:\Users\user\Documents\Downloads\Financial_Fraud_Intelligence_PBIP\Financial_Fraud_Intelligence_PBIP\Data\ (create the folders if needed).
2. Open pp.pbip in Power BI Desktop.
3. If prompted, allow Power BI to load the local CSV files. If a source error appears, use Transform data > Data source settings / Advanced Editor to confirm the path.

THEME
In Power BI Desktop: View > Themes > Browse for themes > select Fraud_Intelligence_Theme.json.

IMPORTANT NOTES
- PaySim step is a simulated time index, not a calendar date.
- The executive KPI summary reports 6,362,620 transactions, 8,213 fraud transactions, 0.129082% fraud rate, and 12,056,415,427.84 fraud amount.
- Model metrics are taken from Model_Comparison.csv. XGBoost has lower estimated cost (1,885 vs 5,160) and higher recall (0.9952 vs 0.9782) in the supplied comparison.
- The original project model and report were used as the starting point. This generated PBIP report definition has not been opened/validated in Power BI Desktop in this environment. Please inspect after opening and save from Desktop.
- Fraud Investigation charts show aggregate predictions by type/step. They are not a live case-management system.
