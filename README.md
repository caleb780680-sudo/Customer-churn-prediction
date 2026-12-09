# Customer Churn Prediction Analysis Using Python

## 1. Project Overview
This project analyzes customer demographic, service, and billing data using Python to understand customer retention patterns and identify key factors associated with customer churn. The workflow covers data cleaning, data transformation, feature engineering, exploratory data analysis (EDA), statistical comparisons, and visual reporting in Google Colab.

## 2. Data Source

| Dataset Detail | Information |
| :--- | :--- |
| **Dataset Name** | Churn Prediction Dataset (`scikit-learn/churn-prediction`) |
| **Source Platform** | Hugging Face (`https://huggingface.co/datasets/scikit-learn/churn-prediction`) |
| **Format** | CSV / Tabular Dataset |
| **Key Attributes** | `customerID`, `gender`, `SeniorCitizen`, `Partner`, `Dependents`, `tenure`, `PhoneService`, `MonthlyCharges`, `TotalCharges`, and target `Churn` |

## 3. Problem Statement
Customer churn directly affects recurring revenue and long-term business growth. Retaining existing customers is often more cost-effective than acquiring new ones, making it essential to examine how customer tenure, monthly billing amounts, and service usage relate to customer churn.

## 4. Objectives
- Perform exploratory data analysis (EDA) on the customer churn dataset using Python.
- Clean and preprocess raw records by handling duplicate rows, missing values, and data type conversions.
- Engineer additional columns (`Total_Estimated_Charges` and `Tenure_Group`) to support deeper customer segmentation.
- Conduct univariate, bivariate, and multivariate analyses along with statistical comparisons to identify churn patterns.
- Document clear insights, data quality checks, limitations/next steps, and actionable retention recommendations.

## 5. Tools & Technologies
- **Programming Language:** Python
- **Data Manipulation & Analysis:** Pandas, NumPy, SciPy
- **Data Visualization:** Matplotlib, Seaborn
- **Environment & Version Control:** Google Colab, Git, GitHub

## 6. Data Pre-Processing & Feature Engineering
- Checked for duplicate rows and missing values across dataset columns, applying data cleaning and median/mode imputation where appropriate.
- Converted data types and encoded categorical attributes into suitable analytical formats.
- Engineered extra calculated columns (`Total_Estimated_Charges` and `Tenure_Group` covering Short-Term, Medium-Term, and Long-Term segments).
- Validated final dataset dimensions and summary statistics prior to final analysis.

## 7. Exploratory Data Analysis & Visualizations
- **Univariate Analysis:** Examined target distribution (`Churn` vs. retained customers) and key numeric distributions such as `tenure` and `MonthlyCharges`.
- **Bivariate Analysis:** Evaluated relationships between customer attributes and churn using correlation analysis, heatmaps, and grouped comparisons.
- **Multivariate Analysis:** Inspected multi-feature relationships across customer segments to uncover behavioral and risk patterns.

## 8. Statistical Analysis & Key Metrics

| Metric / Feature | Mean (Colab Output) | Std. Deviation | Skewness |
| :--- | :--- | :--- | :--- |
| **Churn Rate (`Churn`)** | `0.265370` (~26.54% Churn / ~73.46% Retained) | `0.441561` | — |
| **Tenure (`tenure`)** | `32.371149` | `24.559481` | `0.239540` |
| **Monthly Charges (`MonthlyCharges`)** | `64.761692` | `30.090047` | `-0.220524` |
| **Total Charges (`TotalCharges`)** | `2257.794122` | `1888.693496` | `0.015857` |

## 9. Validation & Data Quality Checks
- Verified post-cleaning data integrity by checking for remaining missing values, duplicate rows, and consistent data types across all columns.
- Cross-checked engineered features (`Total_Estimated_Charges` and `Tenure_Group`) against base columns to confirm logical consistency.
- Reviewed visual, statistical, and outlier/skewness outputs to ensure findings align with the cleaned dataset.

## 10. Key Insights & Conclusion
- Shorter customer tenure and higher monthly charges are closely associated with higher churn likelihood, whereas longer-tenured customers tend to show stronger retention.
- Grouping customers by tenure and billing profiles helps businesses identify high-risk segments earlier and design targeted retention initiatives.

## 11. Limitations & Future Scope
- Current analysis focuses on exploratory data analysis, feature engineering, and statistical/visual insights rather than a deployed predictive model.
- Future work can include training and comparing classification models (such as Logistic Regression, Random Forest, or Gradient Boosting) with cross-validation and probability threshold tuning.

## 12. Repository Contents

| File Name | Purpose |
| :--- | :--- |
| **`Customer Churn Prediction Analysis.ipynb`** | Google Colab notebook containing data loading, cleaning, feature engineering, EDA, statistical analysis, and visualizations |
| **`README.md`** | Project documentation covering objectives, methodology, key metrics, validation checks, and conclusions |
