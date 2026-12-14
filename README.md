# Customer Churn Analysis

An exploratory data analysis project that examines customer churn, subscription details, and customer support activity using Python, Pandas, NumPy, SQLite, Matplotlib, and Seaborn.

The objective is to prepare customer data, calculate key business metrics, explore churn patterns, and visualize factors that may be associated with customer churn.

## Project Overview

Customer churn occurs when customers stop using a company's product or service. Understanding churn can help a business identify retention challenges and investigate where customer experience may need improvement.

In this project, customer, subscription, and support data are combined to explore churn behaviour and calculate business KPIs.

## Objectives

- Import Excel data and store individual sheets as SQLite tables.
- Load SQL tables into Pandas DataFrames.
- Clean and standardize customer, subscription, and support data.
- Handle missing values and convert date columns to datetime.
- Identify and manage duplicate customer support records before merging.
- Create churn-related features.
- Calculate customer and revenue-related KPIs.
- Explore churn by plan type, state, and cancellation month.
- Visualize relationships between selected variables.

## Tools & Technologies

- **Python** – Analysis and data manipulation
- **Pandas** – Data cleaning, transformation, grouping, and merging
- **NumPy** – Feature creation and numerical operations
- **SQLite / SQL** – Storing and querying tables
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical plots and correlation heatmaps
- **Jupyter Notebook** – Project development and documentation

## Dataset

The notebook expects an Excel workbook named:

`customer_churn_data_raw.xlsx`

It reads the workbook's sheets and stores them as separate tables in a SQLite database. Based on the notebook, the project works with these three tables:

| Table | Description |
|---|---|
| `db_customer` | Customer details such as name, country, state, gender, and date of birth |
| `db_subscription` | Subscription dates, plan and contract types, monthly charges, cancellation details, CLTV, and churn score |
| `db_support` | Complaint dates, escalations, and customer satisfaction scores |

**Data note:** The Excel workbook is an input dependency and is not included in this repository unless you have separately uploaded it. Add the workbook only if you have permission to share it and it contains no sensitive personal information. If the data is not public, provide instructions for obtaining it rather than publishing private customer records.

## Project Workflow

### 1. Data Import and Database Creation
- Read the Excel workbook using Pandas.
- Create a SQLite database named `customer_churn.db`.
- Store each Excel sheet as a separate SQL table.
- Retrieve table names and load the tables into separate DataFrames.

### 2. Data Cleaning and Preprocessing
- Rename `name` to `customer_name`.
- Convert date columns, including date of birth, subscription dates, cancellation dates, and complaint dates, to datetime.
- Standardize gender values (`Men` and `Women` to `Male` and `Female`).
- Fill missing country values using the state-to-country mapping available in the customer data.
- Remove unused columns from the support table.
- Calculate complaint counts by customer.
- Sort support records by complaint date and retain the latest record per customer before merging.

### 3. Data Transformation
- Create `churn_flag` using cancellation date:
  - `1` – Customer has a cancellation date.
  - `0` – Customer does not have a cancellation date.
- Merge customer, subscription, and support data using `customerid`.
- Calculate customer tenure in days.
- Categorize churn risk using churn score:
  - Low: below 50
  - Medium: 50 to below 70
  - High: 70 or above
- Export the merged dataset as `exported_churn_data.csv`.

### 4. KPI Analysis

The notebook calculates the following metrics:

| KPI | Purpose |
|---|---|
| Churn Rate | Percentage of customers marked as churned |
| Retention Rate | Percentage of customers not marked as churned |
| Churn by Plan Type | Compares churn rates across Basic, Standard, and Premium plans |
| ARPU | Average monthly charges per customer in the analyzed data |
| Average Customer Tenure | Average number of days between subscription start and cancellation/current date |
| Revenue at Risk | Sum of monthly charges for customers marked as churned |
| Escalation Rate | Percentage of records marked as escalated |
| Average Complaints per User | Average recorded complaint count per customer |
| Escalation–Churn Correlation | Correlation between the encoded escalation indicator and churn flag |

### 5. Exploratory Data Analysis and Visualization

The notebook includes:
- Monthly churn trend line chart
- Churn rate by plan type
- Churn rate by state
- Correlation heatmaps
- Pair plot
- Categorical comparison of monthly charges by plan, gender, and churn-risk group
- Pivot tables for plan-level churn, customer count, and monthly charges

## Key Results

The following values are the outputs recorded in the current notebook. They reflect the dataset used when the notebook was last run; results may change if the input data changes.

| Metric | Notebook result |
|---|---:|
| Churn Rate | 28.57% |
| Retention Rate | 71.43% |
| Average Monthly Charges (ARPU) | 18.85 |
| Average Customer Tenure | 1,599 days |
| Revenue at Risk (as labelled in notebook) | 73.94 |
| Escalation Rate | 19.05% |
| Average Complaints per User | 0.43 |
| Escalation–Churn Correlation | 0.77 |

### Churn Rate by Plan Type

| Plan | Churn Rate |
|---|---:|
| Basic | 60.00% |
| Premium | 14.29% |
| Standard | 22.22% |

### Initial Observations

- The Basic plan has the highest churn rate in this dataset.
- The Premium plan has the lowest churn rate in this dataset.
- The recorded escalation indicator and churn flag have a positive correlation of 0.77.
- The overall churn rate is 28.57% in the analyzed sample.

These are descriptive observations from the available data. Correlation does not establish that escalations cause churn, and the sample is small; results should not be generalized without further validation.

## Repository Structure

A suggested repository layout:

```text
customer-churn-analysis/
│
├── churn_analysis.ipynb
├── customer_churn_data_raw.xlsx
├── README.md
├── requirements.txt
├── .gitignore
│
└── screenshots/
    ├── churn_by_plan.png
    ├── monthly_churn_trend.png
    └── correlation_heatmap.png
```

The Excel workbook and generated CSV/database files are optional repository files. Include them only when sharing is permitted. The notebook creates the SQLite database and exported CSV when it is run.

## How to Run the Project

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
cd <your-repository-folder>
```

### 2. Install dependencies

It is recommended to use a virtual environment.

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

### 3. Add the input dataset

Place `customer_churn_data_raw.xlsx` in the same folder as the notebook. The workbook should contain the customer, subscription, and support sheets expected by the notebook.

### 4. Open the notebook

```bash
jupyter notebook
```

Open `churn_analysis.ipynb` and run the cells from top to bottom.

The notebook generates `customer_churn.db` and `exported_churn_data.csv` during execution.

## Future Improvements

- Add a deeper analysis of churn by contract type and subscription type.
- Compare churn and revenue across states.
- Investigate cancellation reasons and customer satisfaction scores.
- Improve visual labels and percentage formatting.
- Validate the impact of duplicate support records and missing support data.
- Add an interactive dashboard using Power BI or Tableau.
- Explore predictive churn modelling after completing further data validation and feature analysis.

## Project Status

**Completed:** Data import, database creation, data cleaning, data transformation, KPI calculations, exploratory analysis, and visualizations included in the notebook.

**Potential next steps:** Further segmentation, additional business questions, dashboard development, and validation on a larger dataset.

## Author

**Mehak**

---

If you find this project useful, feel free to explore the notebook and its analysis.
