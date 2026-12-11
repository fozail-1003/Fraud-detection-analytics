# Financial Fraud Intelligence

A Power BI report project for exploring simulated financial transactions, fraud patterns, and model performance. The repository uses the Power BI Project (PBIP) format and includes the report definition, semantic model, CSV data, and custom report themes.

## Report pages

- **Executive Overview** — summary fraud and transaction KPIs.
- **Fraud Analysis** — fraud patterns across the supplied data.
- **Transaction Intelligence** — transaction activity and characteristics.
- **Model Performance** — comparison of the precomputed model metrics.
- **Fraud Investigation** — aggregated prediction results for further analysis.

## Project contents

| Path | Description |
| --- | --- |
| `pp.pbip` | Power BI project entry point |
| `pp.Report/` | Report pages, visuals, and report resources |
| `pp.SemanticModel/` | Semantic model and Power Query table definitions |
| `Data/` | CSV files used by the semantic model |
| `Fraud_Intelligence_Theme.json` | Custom report theme |

The `Data/` folder contains:

| File | Contents |
| --- | --- |
| `Executive_KPI_Summary.csv` | Executive-level transaction and fraud metrics |
| `Model_Comparison.csv` | Precomputed model evaluation metrics |
| `Summary_By_Step.csv` | Transaction and fraud summaries by PaySim step |
| `Summary_By_Transaction_Type.csv` | Summaries by transaction type |
| `Test_Predictions.csv` | Test-set transaction labels and model probabilities |
| `Data_Dictionary.csv` | Descriptions of selected dataset fields |

## Open the report

1. Install **Power BI Desktop** with support for Power BI Project (`.pbip`) files.
2. Clone or download this repository and keep the `Data/`, `pp.Report/`, and `pp.SemanticModel/` folders together.
3. Open `pp.pbip` in Power BI Desktop.
4. Refresh the data and review the report.

### Configure the CSV data sources

The model's Power Query definitions currently reference CSV files under this Windows path:

```text
C:\Users\user\Documents\Downloads\Financial_Fraud_Intelligence_PBIP\Financial_Fraud_Intelligence_PBIP\Data\
```

If that path does not exist on your machine, open **Transform data** in Power BI Desktop and update the `File.Contents(...)` source path in each of the six queries to point to the matching file in this repository's `Data/` folder. Apply the changes and refresh the report.

### Apply the custom theme

In Power BI Desktop, select **View > Themes > Browse for themes**, then choose `Fraud_Intelligence_Theme.json`.

## Data and interpretation notes

- The `step` field is a simulated PaySim time index, not a calendar date.
- The model comparison uses supplied evaluation results; this project does not train models.
- Fraud investigation visuals summarize prediction data. They are not a live alerting or case-management system.
- The report definition has not been validated in Power BI Desktop in this environment. Review the report and save it from Desktop after configuring the data sources.
