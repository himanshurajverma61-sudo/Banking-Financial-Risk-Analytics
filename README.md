# Banking Financial Risk Analytics

An end-to-end Python and SQL data analytics pipeline designed to evaluate banking loan portfolios, identify default risk drivers, perform hypothesis testing, and automate executive reporting.

## Overview
Financial institutions rely on quantitative risk assessment to minimize loan defaults and optimize credit underwriting. This project processes raw loan records into engineered risk features, runs statistical significance tests across borrower segments, generates SQL validation queries, and outputs visual reports for stakeholders.

## Key Capabilities & Methodology
- **Data Cleaning & Feature Engineering:** Standardizes raw banking records into an analysis-ready dataset (`engineered_loan_dataset.csv`) with derived financial risk indicators.
- **Descriptive & Probability Profiling:** Computes summary distributions (`numeric_descriptive_statistics.csv`) and default probability breakdowns across key loan segments (`probability_summary.csv`).
- **Hypothesis & Statistical Testing:**
  - **Chi-Square Tests (`statistics_chi_square_tests.csv`):** Evaluates relationships between categorical borrower attributes and loan default outcomes.
  - **Welch's t-Tests (`statistics_welch_tests.csv`):** Tests for statistically significant differences in continuous financial metrics between defaulted and non-defaulted loans without assuming equal variance.
- **Correlation & Trend Analysis:** Maps feature relationships (`numeric_correlation_matrix.csv`) and tracks portfolio application volume alongside default rates over time (`monthly_risk_trend.csv`).
- **SQL Integration:** Generates reusable SQL queries (`sql_queries.sql`) to replicate core risk aggregations directly in a relational database.

## Repository Structure

```text
Banking-Financial-Risk-Analytics/
├── banking_financial_risk_analytics.py                  # Main ETL, statistical testing, and visualization script
├── README.md                                          # Project documentation
└── outputs/
    ├── synthetic_input_data.csv                       # Baseline loan portfolio dataset
    ├── engineered_loan_dataset.csv                    # Processed dataset with engineered risk features
    ├── executive_summary.txt                          # High-level risk findings and portfolio summary
    ├── run_report.txt                                 # Pipeline execution log and validation metrics
    ├── sql_queries.sql                                # SQL scripts for portfolio risk queries
    ├── numeric_descriptive_statistics.csv             # Summary statistics across numerical features
    ├── numeric_correlation_matrix.csv                 # Pairwise correlation values
    ├── probability_summary.csv                        # Default probability breakdown by segment
    ├── monthly_risk_trend.csv                         # Time-series application and default data
    ├── statistics_chi_square_tests.csv                # Categorical hypothesis test results
    ├── statistics_welch_tests.csv                     # Numerical hypothesis test results
    ├── loan_amount_distribution_by_outcome.png        # Loan size comparison by repayment status
    ├── monthly_application_and_default_trend.png      # Monthly volume vs. default rate trend chart
    └── numeric_correlation_heatmap.png                # Correlation matrix heatmap
