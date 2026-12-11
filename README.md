# Customer Segmentation, Cohort Retention & Churn Prediction

An end-to-end customer analytics project using the **UCI Online Retail II** dataset. The workflow combines SQL-based data preparation, RFM customer segmentation, cohort retention analysis, geographic revenue analysis, and a time-defined churn/return-propensity model.

> **Model evaluation note:** The earlier notebook derived the churn label from the RFM `Lost` segment while also using RFM variables as predictors. That creates target leakage. Its 94.06% accuracy is therefore **not reported as a valid model result**. The updated modelling approach uses a fixed temporal cutoff and a future observation window.

## Project at a glance

| Component | Scope |
|---|---|
| Dataset | UCI Online Retail II |
| Raw transaction rows | 1,067,371 |
| Clean transaction rows | 805,531 |
| Customers in RFM analysis | 5,891 |
| RFM segments | 7 |
| SQL | PostgreSQL |
| Python | pandas, NumPy, scikit-learn, XGBoost |
| Business intelligence | Excel cohort heatmap and summary workbook |

## Business questions

1. Which customers contribute the greatest share of revenue?
2. Which customer groups may need retention or reactivation campaigns?
3. How does customer retention change across acquisition cohorts?
4. How concentrated is revenue by geography?
5. Can historical customer behaviour help identify customers who do not return in a defined future period?

## Workflow

```text
UCI Online Retail II
        |
        v
Data cleaning & validation (PostgreSQL)
        |
        +------> RFM metrics and 7 customer segments
        |                    |
        |                    v
        |             Segment-level insights
        |
        +------> Cohort retention analysis
        |
        +------> Country-level revenue analysis
        |
        v
Temporal customer modelling (Python)
        |
        v
Evaluation and retention recommendations
```

## Key findings

- **Champions:** 12.4% of customers contribute **50.85% of revenue**.
- **Lost segment:** 24.5% of customers contribute approximately **2.2% of revenue**.
- **Early retention:** Cohort analysis indicates approximately **65% Month-1 churn/drop-off** after the first purchase. This is a cohort-retention observation, not the label used by the predictive model.
- **Seasonality:** A Month-11 retention increase was observed in the cohort output; the Christmas-seasonality explanation should be treated as an interpretation, not a proven causal finding.
- **Geographic concentration:** The United Kingdom contributes **82.98% of revenue**, indicating concentration in one market.

## Churn / return prediction: time-based target and holdout evaluation

The predictive task is defined using time rather than an RFM segment:

- **Cutoff date:** 1 June 2011.
- **Feature window:** customer transaction history available before the cutoff.
- **Target window:** whether a customer makes a qualifying repeat purchase in the following 90 days.
- **Leakage control:** post-cutoff transactions are used only to construct the target, not to calculate model features.
- **Evaluation:** a stratified random holdout within the single cutoff cohort. This is not a later-period out-of-time validation; testing generalisation across later cutoffs remains future work.

The updated notebook calculates metrics for this single-cutoff experiment. Because the test split is random within the same cutoff cohort, it should be treated as an initial holdout evaluation—not proof of performance on a later time period. The notebook compares Logistic Regression and XGBoost and calculates ROC-AUC, accuracy, precision, recall and F1 on a held-out test split. **No fixed performance score is claimed in this README**: run the notebook against the documented dataset to reproduce the current metrics. Model performance is dataset- and cutoff-specific; it does not establish that every customer labelled as a non-returner has permanently churned.

## Repository structure

```text
.
├── 01_data_cleaning.sql
├── 02_rfm_scores.sql
├── 03_segment_summary.sql
├── 04_cohort_retention.sql
├── 05_country_analysis.sql
├── churn_prediction.ipynb
├── customer_segmentation_analysis.xlsx
├── requirements.txt
├── .gitignore
└── data/
    └── README.md
```

## How to run

### 1. Get the dataset

Download **Online Retail II** from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii). Place the workbook in the local `data/` directory. The raw dataset is not committed to this repository.

### 2. Run the SQL workflow

1. Create a PostgreSQL database.
2. Import the transaction data into a table named `online_retail`.
3. Run the SQL files in numeric order: `01` through `05`.
4. Review the output tables and queries before exporting any results.

The SQL scripts assume the source table contains the Online Retail II fields used in the queries, including `Invoice`, `StockCode`, `Description`, `Quantity`, `InvoiceDate`, `Price`, `CustomerID`, and `Country`.

### 3. Set up Python

```bash
python -m venv .venv
```

Activate the environment, then install dependencies:

```bash
pip install -r requirements.txt
```

Open `churn_prediction.ipynb` in Jupyter and follow the dataset path and execution notes in the first section of the notebook.

## Tools and techniques

- **SQL / PostgreSQL:** CTEs, window functions, `PERCENT_RANK()`, date functions, aggregations, joins and cohort calculations.
- **Python:** data preparation, customer-level feature engineering and model evaluation.
- **Customer analytics:** Recency, Frequency, Monetary value, segmentation and cohort retention.
- **Model evaluation:** temporal target construction, ROC-AUC, recall and classification metrics.
- **Excel:** cohort heatmap, RFM details, segment summary and country analysis.

## Business recommendations

- Protect high-value Champions with loyalty benefits and personalised engagement.
- Build win-back campaigns for Lost and At-Risk customers, prioritising by historical value rather than sending the same offer to everyone.
- Investigate the sharp first-month retention drop through onboarding, product discovery and post-purchase communication experiments.
- Monitor non-UK market performance and test targeted growth initiatives to reduce geographic revenue concentration.
- Use model scores to prioritise outreach experiments; measure incremental impact with a control group before scaling campaigns.

## Limitations

- Historical transaction patterns do not explain why a customer stopped purchasing.
- A 90-day non-return label is an operational prediction target, not proof of permanent churn.
- Results depend on the selected cutoff date, observation window and data-cleaning rules.
- The observed associations and seasonal patterns are not causal conclusions.
- Model metrics should be regenerated from the notebook and documented dataset version before external use.

## Author

**Pooja Jain**  
[GitHub](https://github.com/Pooja-Jain01) · [LinkedIn](https://www.linkedin.com/in/poojajain54/)
