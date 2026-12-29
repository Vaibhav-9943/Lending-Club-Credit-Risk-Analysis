# Lending Club – Credit Risk & Borrower Analysis

### End-to-End Data Analytics | Python | MySQL | Power BI

## Public Portfolio Notice

This repository provides a documentation-based overview of the Lending Club Credit Risk Analysis project.

The complete local implementation includes Python ETL pipelines, MySQL business analysis, data validation, and five interactive Power BI dashboard pages.

Source code, datasets, and dashboard files are currently retained locally pending licensing and data publication review.

## Live Interactive Dashboard

[Launch Interactive Dashboard](https://vaibhav-9943.github.io/lending-club-live-demo/)

The public web demo includes:

- Executive Portfolio Overview
- Credit Risk Intelligence
- Borrower Financial Analysis
- Repayment & Recovery Analysis
- Loan Details & Risk Explorer
- Interactive filters and dynamic KPIs

**Data Disclaimer:** This interactive HTML demo uses 1,000 synthetic loan records. The original dataset and Power BI files remain private.

## 1. Project Overview

The Lending Club Credit Risk & Borrower Analysis project is an end-to-end data analytics and business intelligence solution designed to evaluate loan portfolio performance, borrower financial behaviour, credit risk exposure, and repayment performance.

The project integrates Python-based data processing, an automated ETL pipeline, MySQL database management, SQL business analysis, and interactive Power BI dashboards to transform raw lending data into actionable business insights.

## 2. Business Problem

Financial institutions need to monitor loan portfolio performance, understand borrower financial capacity, identify credit risk indicators, and evaluate repayment behaviour.

This project addresses the following business questions:

- Which loan grades and purposes contribute the most to portfolio exposure?
- Which borrower segments demonstrate higher credit stress?
- How do income, debt-to-income ratio, and credit utilization vary across borrower segments?
- What is the observed charge-off rate across loan categories?
- How effectively is the outstanding loan portfolio being recovered?
- How can interactive dashboards support data-driven lending decisions?

## 3. Project Objectives

- Clean and transform raw lending data.
- Develop meaningful credit risk indicators.
- Implement a modular and reusable ETL pipeline.
- Perform automated data quality validation.
- Integrate processed data into MySQL.
- Conduct business analysis using SQL.
- Develop interactive Power BI dashboards.
- Validate dashboard KPIs against SQL results.
- Communicate actionable business insights.

## 4. Technology Stack

| Technology | Application |
|---|---|
| Python 3.12 | Data processing and automation |
| Pandas | Data cleaning and transformation |
| NumPy | Numerical calculations |
| Matplotlib | Data visualization |
| Seaborn | Exploratory data analysis |
| Jupyter Notebook | Interactive data analysis |
| MySQL | Relational database management |
| SQLAlchemy | Python database integration |
| MySQL Connector | Database connectivity |
| Power BI | Business intelligence dashboards |
| DAX | KPI calculations |
| Git & GitHub | Version control and portfolio |
| Anaconda | Environment management |

## 5. Project Architecture

```mermaid
flowchart TD
    A[Raw Lending Club Dataset] --> B[Data Extraction]
    B --> C[Data Cleaning and Transformation]
    C --> D[Feature Engineering]
    D --> E[Data Quality Validation]
    E --> F[Processed Dataset]
    F --> G[MySQL Database]
    G --> H[SQL Business Analysis]
    G --> I[Power BI Data Model]
    I --> J[DAX Measures and KPIs]
    J --> K[Interactive Dashboards]
    H --> L[Business Insights]
    K --> L
```

## 6. Dataset Overview

Lending Club loan data was used for local analytical development. Dataset details are retained locally pending publication review.

## 7. Project Folder Structure

```text
Lending_Club_Credit_Risk_Analysis/
│
├── dashboard/
│   └── Lending_Club_Credit_Risk_Analysis.pbix
│
├── data/
│   ├── raw/
│   └── processed/
│
├── logs/
│   └── etl_pipeline.log
│
├── notebooks/
│   └── Credit Risk and Borrower Anlaysis.ipynb
│
├── reports/
│   └── Lending_Club_Credit_Risk_Analysis_Dashboard.pdf
│
├── sql/
│   ├── q154_etl_verification.sql
│   ├── q155_database_validation.sql
│   ├── q156_data_reconciliation.sql
│   ├── q157_pipeline_verification.sql
│   └── sql_business_analysis.sql
│
├── src/
│   ├── __init__.py
│   ├── config.py
│   ├── create_table.py
│   ├── database.py
│   ├── database_constraints.py
│   ├── etl_pipeline.py
│   ├── extract.py
│   ├── load.py
│   ├── logger.py
│   ├── reconcile.py
│   ├── repeatable_load.py
│   ├── schema_mapping.py
│   ├── test_database.py
│   ├── transaction_manager.py
│   ├── transform.py
│   └── validate.py
│
├── .env.example
├── .gitignore
├── Lending_Club.bat
├── requirements.txt
└── README.md
```

The structure represents the complete local development project. Sensitive files, datasets, backups, and restricted artifacts may be excluded from the public repository.

## 8. Data Cleaning and Preprocessing

The following data preprocessing operations were performed:

- Dataset structure and data type inspection.
- Missing value analysis and treatment.
- Duplicate record identification.
- Text standardization.
- Date format conversion.
- Numerical data validation.
- Financial consistency checks.
- Credit utilization calculation.
- Debt-to-income standardization.
- Processed dataset generation.

## 9. Feature Engineering

Custom analytical features were developed to support borrower segmentation and credit risk analysis.

| Feature | Description |
|---|---|
| issue_year | Loan issuance year |
| issue_month_num | Loan issuance month |
| expected_paid_total | Expected total payment |
| correct_paid_total | Payment consistency indicator |
| correct_principal | Principal repayment validation |
| expected_balance | Expected outstanding principal |
| cr_util_ratio | Credit utilization ratio |
| effective_dti | Application-adjusted debt-to-income ratio |
| high_debt_burden_flag | DTI greater than 40% |
| recent_delinquency_flag | Recent delinquency indicator |
| severe_credit_event_flag | Bankruptcy or tax lien indicator |
| high_credit_stress_flag | Credit utilization greater than 75% |
| risk_intensity_score | Combined credit risk indicator score |

### Risk Intensity Score

The risk intensity score combines four binary risk indicators:

- High Debt Burden
- Recent Delinquency
- Severe Credit Event
- High Credit Stress

The score ranges from 0 to 4 when all required indicators are available.

This score is a rule-based analytical indicator, not a predictive credit scoring model.

## 10. Automated ETL Pipeline

A modular ETL pipeline was developed to automate the data processing workflow.

### Extraction

- Load the raw lending dataset.
- Validate file availability.
- Record dataset dimensions.
- Identify missing values.

### Transformation

- Handle missing values.
- Standardize categorical values.
- Convert date columns.
- Generate analytical features.
- Calculate credit risk indicators.

### Validation

- Validate row and column counts.
- Check duplicate records.
- Validate required columns.
- Verify financial value ranges.
- Validate loan grades and risk scores.

### Loading

- Establish a reusable MySQL database connection.
- Load validated data into MySQL.
- Perform row count reconciliation.
- Validate duplicate records.
- Release database resources.

### Logging and Error Handling

- INFO, WARNING, and ERROR logging.
- Centralized log file management.
- Exception handling.
- Database transaction management.
- Repeatable data loading.

### Final ETL Results

Local data validation and loading completed successfully.

## 11. SQL Business Analysis

A total of 35 business analysis queries were developed using MySQL.

The analysis was organized into six categories:

1. Database and Data Exploration
2. Loan Portfolio Analysis
3. Borrower Financial Analysis
4. Credit Risk and Default Analysis
5. Advanced SQL Business Analysis
6. Business KPIs and Dashboard-Ready Queries

### SQL Concepts Applied

- SELECT and WHERE
- GROUP BY and HAVING
- Aggregate functions
- CASE WHEN expressions
- Conditional aggregation
- Subqueries
- Window functions
- Ranking functions
- Business KPI calculations
- Data reconciliation

## 12. Power BI Data Model

A star schema data model was developed to support efficient filtering and analytical reporting.

### Fact Table

- Fact_Loans

### Dimension Tables

- Dim_Date
- Dim_Grade
- Dim_State
- Dim_Loan_Purpose
- Dim_Loan_Status
- Dim_Homeownership
- Dim_Application_Type

A dedicated measures table was created to organize DAX calculations.

The model uses active one-to-many relationships with single-direction filtering from dimension tables to the fact table.

## 13. Power BI Dashboard

The dashboard consists of five interactive analytical pages.

### Page 1 – Executive Overview

Provides a consolidated view of loan portfolio performance, loan distribution, outstanding balances, interest received, and portfolio risk indicators.

### Page 2 – Credit Risk Intelligence

Analyzes charge-off rates, risk score distribution, credit stress, severe credit events, and risk exposure across loan grades and purposes.

### Page 3 – Borrower Financial Analysis

Evaluates borrower income, debt-to-income ratios, credit utilization, homeownership, and application types.

### Page 4 – Repayment & Recovery Analysis

Monitors principal recovery, interest received, outstanding exposure, payment composition, and repayment performance by loan issuance cohort.

### Page 5 – Loan Details & Risk Explorer

Provides detailed loan-level analysis through interactive filters and conditional formatting.

### Dashboard Features

- Premium dark banking-themed design
- Interactive slicers
- Custom page navigation
- Dynamic KPI cards
- Cross-filtering and cross-highlighting
- Conditional formatting
- Risk exposure matrix
- Loan-level exploration
- SQL-to-Power BI KPI reconciliation

### Dashboard Preview

#### 1. Executive Portfolio Overview

Dashboard preview retained locally pending publication review.

#### 2. Credit Risk Intelligence

Dashboard preview retained locally pending publication review.

#### 3. Borrower Financial Analysis

Dashboard preview retained locally pending publication review.

#### 4. Repayment & Recovery Analysis

Dashboard preview retained locally pending publication review.

#### 5. Loan Details & Risk Explorer

Interactive loan-level analysis with borrower financial indicators, risk scores, repayment metrics, and dynamic filtering.

The detailed screenshot is retained locally to protect borrower-level financial information.

---

## 14. Key Performance Indicators

KPI results and detailed business insights are retained locally pending data publication review.

## 16. Business Recommendations

- Monitor portfolio concentration across major loan purposes.
- Review borrower segments with elevated credit utilization.
- Track delinquency and severe credit event indicators.
- Monitor outstanding balances across loan grades.
- Evaluate repayment performance by loan issuance cohort.
- Consider segment size when interpreting credit risk percentages.
- Maintain automated data quality checks and KPI reconciliation.

## 17. Local Installation and Project Setup

The following instructions document the local development environment. The public repository does not currently contain the complete executable implementation.

### Prerequisites

- Python 3.12
- Anaconda
- MySQL Server
- MySQL Workbench
- Power BI Desktop
- Git

### Create Python Environment

```bash
conda create -n lending_club_env python=3.12
conda activate lending_club_env
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

The requirements file represents the development environment snapshot. Compatibility across other operating systems has not been independently tested.

### Configure Database Credentials

Create a local `.env` file using `.env.example` as a template.

```ini
DB_HOST=localhost
DB_PORT=3306
DB_USER=your_mysql_username
DB_PASSWORD=your_mysql_password
DB_NAME=lending_club_db
```

### Prepare MySQL Database

```sql
CREATE DATABASE IF NOT EXISTS lending_club_db;
```

### Prepare Dataset

Obtain the authorized source dataset and place the CSV file inside:

```text
data/raw/loans_full_schema.csv
```

Create the required data and log directories if they are not already present.

### Run ETL Pipeline

From the project root directory:

```bash
python -m src.etl_pipeline
```

### Open Jupyter Notebook

```bash
jupyter notebook
```

Navigate to the notebooks directory and open the analysis notebook if available.

### SQL Analysis

Execute the queries in `sql/sql_business_analysis.sql` using MySQL Workbench after successfully loading the data.

### Power BI Dashboard

Open the Power BI report if available, configure the local MySQL data source, and refresh the data.

## 18. Data Security and Privacy

The project implements the following security practices:

- Environment-based database credentials.
- Centralized configuration management.
- Git exclusion rules for sensitive files.
- Exclusion of raw and processed datasets.
- Exclusion of log files and backup files.
- Notebook output path sanitization.
- Separation of credentials from source code.

Actual database credentials are not intended for public distribution.

Dataset redistribution permissions must be confirmed before publishing borrower-level data, notebook outputs, or embedded Power BI datasets.

## 19. Project Limitations

- The analysis represents a dataset snapshot rather than a complete loan lifecycle.
- The charge-off rate is an observed portfolio metric, not a predicted probability of default.
- Most loans are classified as current, limiting conclusions about final repayment outcomes.
- The risk intensity score is rule-based and has not been validated as a predictive model.
- Two loans have unavailable risk scores due to undefined credit utilization.
- Small borrower segments may produce unstable percentages.
- The selected high debt burden threshold identifies no loans in this dataset.
- Principal recovery and outstanding balance rates are calculated independently from the recorded source values.
- Monthly repayment analysis is grouped by loan issuance month, not actual payment transaction date.

## 20. Dataset Attribution

This project uses Lending Club loan data for educational, analytical, and professional portfolio purposes.

The original dataset belongs to its respective owners. The project focuses on data transformation, analytical feature engineering, ETL automation, SQL analysis, and business intelligence reporting.

Dataset redistribution permissions and applicable attribution requirements must be verified before public distribution.

## 21. Future Enhancements

- Machine learning-based default prediction.
- Probability of default estimation.
- Automated credit risk segmentation.
- Scheduled ETL execution.
- Cloud database integration.
- Automated dashboard refresh.
- Advanced portfolio monitoring.
- Predictive repayment analysis.

## 22. Project Status

| Project Phase | Status |
|---|---|
| Data Understanding | Completed |
| Data Cleaning | Completed |
| Feature Engineering | Completed |
| Exploratory Data Analysis | Completed |
| Data Quality Validation | Completed |
| Modular Python Development | Completed |
| Automated ETL Pipeline | Completed |
| MySQL Integration | Completed |
| SQL Business Analysis | Completed |
| Power BI Dashboard | Completed |
| GitHub Portfolio Documentation | In Progress |

## 23. Author

**Vaibhav Sarode**

Data Analytics & Data Science with Generative AI

**Technical Skills:** Python | SQL | MySQL | Power BI | Excel | Statistics | Data Visualization | ETL

This project demonstrates practical experience in end-to-end data analytics, database integration, business intelligence, data quality management, and credit risk analysis.

---

### Thank You for Exploring This Project

If you find this project useful, consider giving the repository a star and sharing your feedback.
