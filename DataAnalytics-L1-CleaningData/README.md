# Data Cleaning - Oasis Infobyte

## Data Analytics Internship | Level 1, Task 3

**Author:** Basmala Zeid Abdelsalam

## Dataset
Messy Customer Data (10K records) from Kaggle - a synthetic customer dataset intentionally corrupted with real-world data quality issues.

## Problems Found
- 666 duplicate rows
- One completely empty column
- Missing values written as text placeholders (unknown, N/A, -, ?)
- Impossible ages (negative values and 999)
- Outlier order amounts (negative and 1,000,000)
- Inconsistent formats for names, countries, and account status
- Signup dates in multiple formats
- Wrong data types (age and amount stored as text)

## Cleaning Steps
1. Data quality report
2. Removed empty column and duplicates
3. Cleaned age and filled missing values with the median
4. Detected outliers with IQR and capped extreme values
5. Standardized text formats
6. Cleaned emails and converted dates to datetime
7. Corrected all data types
8. Saved the cleaned dataset

## Results
- Rows: 10,666 → 10,000
- Duplicates: 666 → 0
- Missing values: 12,783 → 1,146 (only emails and notes, which cannot be invented)

## Tools
Python, pandas, numpy, Jupyter Notebook