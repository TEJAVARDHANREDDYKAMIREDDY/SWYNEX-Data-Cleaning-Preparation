# SWYNEX-Data-Cleaning-Preparation

# SWYNEX Internship – Task 1
## Data Cleaning & Preparation Using Python

### Project Overview
This project focuses on cleaning and preparing a raw dataset for data analysis as part of **Task 1 of the SWYNEX Technologies Internship**.

The main objective is to identify and handle missing values, analyze inconsistent data, handle incorrect data types, and prepare a clean and reliable dataset for further analysis.

### Tools & Technologies Used
- **Python**
- **Pandas** – Data manipulation and cleaning
- **NumPy** – Numerical operations
- **Google Colab** – Development environment

### Dataset Description
The project uses a loan applicant dataset containing information related to applicants' income, investments, bank balance, credit score, interest rate, tax returns, collateral, property value, and loan details.

### Data Cleaning & Preparation Steps

**Step 1: Load the Dataset**
- Imported the dataset using the Pandas library.
- Loaded the raw CSV file into a Pandas DataFrame.

**Step 2: Initial Data Inspection**
- Checked the dataset structure using `df.info()`.
- Identified missing values using `df.isnull().sum()`.
- Checked numerical and categorical data types.
- Examined the dataset using `df.head()` and `df.describe()`.

**Step 3: Handle Missing Values in Other_Income and Investments**
- Replaced missing values in `Other_Income` and `Investments` with 0.
- Assumed that missing entries represented no additional income or investments.

**Step 4: Handle Missing Numerical Values**
- Filled missing values in the following columns using the median:
  - `Bank_Balance`
  - `Credit_Score`
  - `Interest_Rate`
- Used the median to reduce the influence of extreme values.

**Step 5: Handle Missing Categorical Values**
- Filled missing values in `Tax_Return_Filed` using the mode.
- Used the most frequently occurring category to maintain consistency.

**Step 6: Analyze Property_Value**
- Analyzed missing values in `Property_Value` based on the `Collateral` column.
- Identified applicants with and without collateral.

**Step 7: Handle Property_Value for Applicants Without Collateral**
- Replaced missing `Property_Value` values with 0 for applicants having no collateral.

**Step 8: Handle Remaining Property_Value Missing Values**
- Filled the remaining missing `Property_Value` values with the median for applicants having collateral.

**Step 9: Handle Missing Collateral_Value**
- Replaced missing `Collateral_Value` values with 0 for applicants having no collateral.

**Step 10: Recalculate Loan-to-Value (LTV) Ratio**
- Recalculated the `Loan_to_Value` ratio using Loan Amount and Collateral Value.
- Ensured the LTV values reflected the updated collateral information.

**Formula:**

LTV = (Loan Amount / Collateral Value) × 100

**Step 11: Final Data Validation**
- Performed a final missing-value check.
- Verified the cleaned dataset.
- Ensured the dataset was ready for further analysis.

### Key Learnings
- Learned how to inspect and understand raw datasets.
- Gained practical experience handling missing values.
- Understood the difference between numerical and categorical data.
- Learned when to use mean, median, and mode for missing-value treatment.
- Understood conditional data cleaning based on business logic.
- Practiced recalculating derived analytical columns.
- Improved data preparation and validation skills using Python.

### Project Outcome
Successfully cleaned and prepared the loan applicant dataset by handling missing values and updating the Loan-to-Value ratio.

The cleaned dataset is now ready for further data analysis and visualization.

### Repository Structure

```text
SWYNEX-Data-Cleaning-Preparation/
│
├── Dataset/
│   ├── Raw_Dataset.csv
│   └── Cleaned_Dataset.csv
│
├── Notebook/
│   └── Data_Cleaning.ipynb
│
└── README.md
```

### Internship Information
- **Organization:** SWYNEX Technologies
- **Internship:** Python Internship
- **Task:** Task 1 – Data Cleaning & Preparation
- **Domain:** Data Analytics / Python

### Conclusion
This project provided practical experience in cleaning raw datasets using Python and Pandas. It helped improve my understanding of data quality, missing-value treatment, and preparing reliable datasets for analytical purposes.

**#SWYNEX #PythonInternship #DataCleaning #Python #Pandas #DataAnalytics #DataPreparation**
