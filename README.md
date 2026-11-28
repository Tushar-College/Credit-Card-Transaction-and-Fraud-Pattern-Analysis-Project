# Project Details

## 1. Project Overview

This project focuses on analysing credit card transactions to understand transaction patterns and identify factors that may be associated with fraudulent activities.

Using Python and its data analysis libraries, the project explores transaction amounts, transaction timings, merchant categories, locations, and other transaction-related features.

The main objective is to perform Exploratory Data Analysis (EDA) and understand how different transaction characteristics relate to potential fraud.

**Note:** This project uses a synthetically generated dataset for educational and analytical purposes. It does not contain real customer or banking information.

## 2. Project Objectives

- Analyse credit card transaction data.
- Understand the distribution of fraudulent and legitimate transactions.
- Identify transaction patterns based on amount and time.
- Explore fraud distribution across different merchant categories.
- Examine relationships between transaction features.
- Create meaningful visualisations to communicate findings.

## 3. Technologies and Libraries Used

The project is developed using Python in Google Colab / Jupyter Notebook.

The following libraries are used:

| Library | Purpose |
|---|---|
| NumPy | Numerical operations and data generation |
| Pandas | Data manipulation and analysis |
| Matplotlib | Data visualisation |
| Seaborn | Statistical visualisation |
| Warnings | Managing unnecessary warning messages |

## 4. Dataset Description

The dataset contains 10,000 synthetically generated credit card transaction records.

It includes the following columns:

| Column | Description |
|---|---|
| transaction_id | Unique transaction identifier |
| transaction_amount | Amount of the transaction |
| transaction_hour | Hour when the transaction occurred |
| merchant_category | Category of the merchant |
| country | Country where the transaction occurred |
| card_age_days | Age of the credit card in days |
| transactions_last_24h | Number of transactions in the last 24 hours |
| distance_from_home_km | Distance of the transaction from the cardholder's home |
| international_transaction | Indicates whether the transaction was international |
| online_transaction | Indicates whether the transaction was online |
| new_device | Indicates whether a new device was used |
| is_fraud | Indicates whether the transaction was labelled as fraudulent |

The `is_fraud` column contains the fraud labels used for analysis.

## 5. Project Workflow

The project follows these steps:

1. **Data Generation:** Generate a synthetic dataset containing 10,000 transaction records.
2. **Data Inspection:** Examine the dataset, its columns, data types, and structure.
3. **Data Cleaning:** Check for missing values and duplicate records and prepare the data for analysis.
4. **Exploratory Data Analysis:** Analyse transaction patterns using Pandas.
5. **Data Visualisation:** Create charts using Matplotlib and Seaborn.
6. **Data Export:** Save the original dataset, cleaned dataset, and fraud summary as CSV files.

## 6. Analysis and Visualisations

The project includes the following visualisations:

- Fraud vs. Non-Fraud Transaction Distribution
- Transaction Amount Distribution
- Transaction Amount Comparison by Fraud Status
- Fraud Distribution Across Merchant Categories
- Fraud Patterns by Transaction Hour
- Correlation Heatmap of Numerical Features

These visualisations help explore differences and relationships within the generated transaction data.

## 7. Project Files

The repository contains the following files:

```text
Credit-Card-Fraud-Analysis/
│
├── Project.ipynb
├── all_transaction_data.csv
├── cleaned_transactions.csv
├── fraud_summary.csv
└── README.md
```

| File | Description |
|---|---|
| Project.ipynb | Main Python notebook containing the complete analysis |
| all_transaction_data.csv | Original generated transaction dataset |
| cleaned_transactions.csv | Cleaned transaction dataset |
| fraud_summary.csv | Summary of fraud-related analysis |
| README.md | Project documentation |

## 8. How to Run the Project

You can run this project using Google Colab or Jupyter Notebook.

**Using Google Colab:**

1. Download or clone this repository.
2. Open Google Colab.
3. Upload `Project.ipynb`.
4. Open the notebook.
5. Run all cells from beginning to end.
6. View the generated outputs and visualisations.

**Required Libraries:**

```python
pip install numpy pandas matplotlib seaborn
```

## 9. Limitations

- The dataset is synthetically generated and does not represent real banking transactions.
- Fraud labels are artificially assigned using predefined risk-based conditions.
- The analysis identifies patterns in the generated dataset, not verified real-world fraud indicators.
- No machine learning model is implemented in this version of the project.

## 10. Conclusion

This project demonstrates how Python can be used for data cleaning, exploratory data analysis, and data visualisation.

By analysing transaction-related features, the project explores patterns associated with fraud labels and demonstrates how data analysis techniques can help extract useful insights from structured datasets.

## 11. Author

**Project:** Credit Card Transaction and Fraud Pattern Analysis

**Tools:** Python, NumPy, Pandas, Matplotlib, Seaborn

**Environment:** Google Colab / Jupyter Notebook
