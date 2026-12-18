# SWYNEX – Loan Approval Data Analysis

## Project Overview

This project was completed as part of **Task 1 – Data Cleaning & Preparation** and **Task 2 – Exploratory Data Analysis (EDA)** of the SWYNEX Technologies Python Internship.

The main objective is to clean and prepare a raw loan applicant dataset, perform exploratory data analysis, identify important trends and patterns, and generate meaningful business insights related to loan approval.

## Tools & Technologies Used

- **Python** – Data analysis and programming
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Google Colab** – Development environment
- **GitHub** – Project documentation and version control

## Dataset Description

The project uses a Loan Approval Prediction dataset containing **20,000 records and 39 columns**.

The dataset includes applicant information such as:

- Age, Gender, Education and Employment Type
- Monthly Income and Annual Income
- Bank Balance, Savings and Investments
- Credit Score and Credit History
- Loan Amount and Loan Tenure
- Interest Rate and Debt-to-Income Ratio
- Collateral and Property Value
- Loan Status (Approved / Rejected)

---

# Task 1 – Data Cleaning & Preparation

## Data Cleaning Steps

1. Loaded the raw CSV dataset using Pandas.
2. Inspected dataset structure, data types and missing values.
3. Replaced missing `Other_Income` and `Investments` values with 0.
4. Filled missing `Bank_Balance`, `Credit_Score` and `Interest_Rate` using median.
5. Filled missing `Tax_Return_Filed` using mode.
6. Analyzed missing `Property_Value` based on collateral status.
7. Replaced missing property values with 0 for applicants without collateral.
8. Filled remaining missing property values using median for applicants with collateral.
9. Replaced missing `Collateral_Value` with 0 for applicants without collateral.
10. Recalculated the `Loan_to_Value` ratio.
11. Performed final data validation and missing-value checks.

**LTV Formula:**

LTV = (Loan Amount / Collateral Value) × 100

## Task 1 Outcome

Successfully cleaned and prepared the loan applicant dataset for further analysis by handling missing values and recalculating derived values.

---

# Task 2 – Exploratory Data Analysis (EDA)

## EDA Objectives

- Calculate important business KPIs.
- Analyze loan approval and rejection patterns.
- Understand applicant demographics and financial profiles.
- Identify relationships between financial factors and loan status.
- Create visualizations to communicate findings.
- Generate meaningful business insights.

## Key Performance Indicators (KPIs)

The following 8 KPIs were calculated:

1. Total Loan Applications
2. Total Approved Applications
3. Total Rejected Applications
4. Loan Approval Rate
5. Loan Rejection Rate
6. Average Loan Amount
7. Average Credit Score
8. Average Interest Rate

## Data Visualizations

Created the following 8 charts using Matplotlib and Seaborn:

1. Loan Status Distribution – Pie Chart
2. Age Group Distribution – Bar Chart
3. Loan Approval by Employment Type – Bar Chart
4. Credit Score vs Loan Status – Bar Chart
5. Debt-to-Income vs Loan Status – Box Plot
6. Loan Approval by Collateral – Bar Chart
7. Average Loan Amount by Loan Purpose – Bar Chart
8. Average Interest Rate by Loan Purpose – Bar Chart

## Key Business Insights

Based on the exploratory data analysis, the following insights were identified:

**1. Loan Status Distribution**

- 64.3% of loan applications were approved.
- 35.7% of applications were rejected.
- The approval rate was higher than the rejection rate.

**2. Age Group Analysis**

- Applicants aged 25–35 submitted the highest number of applications.
- Applicants above 55 submitted the lowest number of applications.

**3. Employment Type Analysis**

- Private-sector applicants had the highest number of approved applications (6,623).
- Unemployed applicants had the lowest number of approved applications (42).

**4. Credit Score Analysis**

- Approved applicants had an average credit score of 659.
- Rejected applicants had an average credit score of 521.
- Higher credit scores were associated with more loan approvals.

**5. Debt-to-Income Analysis**

- Approved applicants generally had lower Debt-to-Income (DTI) values.
- Rejected applicants showed higher DTI values.
- Higher debt burden was associated with loan rejection.

**6. Collateral Analysis**

- 7,980 applicants had collateral.
- 4,876 applicants had no collateral.

**7. Loan Purpose Analysis**

- Home loans had the highest average loan amount of 3,758,618.
- Medical loans had the lowest average loan amount of 423,798.

**8. Education Analysis**

- Graduates submitted the highest number of applications (4,769).
- PhD applicants submitted the lowest number of applications (447).

**9. Loan Tenure Analysis**

- Home loans had the highest average loan tenure of 22.27.
- Medical loans had the lowest average loan tenure of 3.22.

## Business Recommendations

- Consider credit score as an important factor during loan evaluation.
- Carefully evaluate applicants with high Debt-to-Income ratios.
- Analyze loan approval patterns across different employment categories.
- Consider loan purpose and loan tenure when assessing loan applications.
- Evaluate collateral information as part of the overall risk assessment.

## Key Learnings

- Gained practical experience in data cleaning using Pandas.
- Learned to handle missing numerical and categorical values.
- Improved understanding of EDA techniques.
- Practiced calculating business KPIs.
- Learned to create charts using Matplotlib and Seaborn.
- Developed the ability to identify trends and patterns in datasets.
- Improved analytical thinking and business insight generation.

## Project Outcome

Successfully completed data cleaning and exploratory data analysis on a loan applicant dataset containing 20,000 records and 39 columns.

The project helped identify important patterns related to loan approval, applicant demographics, credit scores, debt-to-income ratios, collateral, loan amounts and loan tenure.

The cleaned dataset and EDA findings provide a foundation for understanding loan application patterns and supporting data-driven business decisions.

## Repository Structure

```text
SWYNEX-Exploratory-Data-Analysis/
│
├── Loan Approval Prediction Dataset1.csv
├── Cleaned_Loan_Approval_Prediction_Dataset.xlsx
├── SWYNEX_Exploratory_Data_Analysis.ipynb
└── README.md
```

## Internship Information

- **Organization:** SWYNEX Technologies
- **Internship:** Python Internship
- **Tasks:** Task 1 – Data Cleaning & Preparation; Task 2 – Exploratory Data Analysis
- **Domain:** Data Analytics / Python

## Conclusion

Through these two tasks, I gained hands-on experience in preparing raw data, performing exploratory analysis, creating meaningful visualizations and generating business insights using Python.

This project strengthened my practical knowledge of Python, Pandas, NumPy, Matplotlib and Seaborn.

---

**#SWYNEX #PythonInternship #ExploratoryDataAnalysis #DataCleaning #Python #Pandas #NumPy #Matplotlib #Seaborn #DataAnalytics**
