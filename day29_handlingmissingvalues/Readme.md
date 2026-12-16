# Day 29 – Handling Missing Data & Data Reshaping in Pandas

## Overview

Today, I explored how to identify, analyze, and handle missing values in Pandas DataFrames. I also practiced removing duplicate records, replacing values, and reshaping datasets using `pivot()` and `pivot_table()`.

The objective was to understand data-cleaning techniques and prepare datasets for further analysis.

## Topics Covered

### 1. Identifying Missing Values
- `isnull()` – Identifies missing values.
- `isna()` – Detects missing values.
- `notnull()` – Identifies non-missing values.
- `isnull().sum()` – Counts missing values in each column.
- `isna().sum()` – Counts missing values in each column.
- `notnull().sum()` – Counts non-missing values in each column.

### 2. Handling Missing Values
- `dropna()` – Removes rows containing missing values.
- `dropna(axis=1)` – Removes columns containing missing values.
- `dropna(how='all')` – Removes rows where all values are missing.
- `fillna()` – Replaces missing values with specified values.
- `ffill()` – Fills missing values using the previous valid value.
- `bfill()` – Fills missing values using the next valid value.

### 3. Data Replacement and Type Conversion
- `replace()` – Replaces specified values with new values.
- `astype()` – Converts a column or Series into a specified data type.
- Using `mean()` to calculate the average and fill missing numerical values.

### 4. Removing Duplicate Records
- `drop_duplicates()` – Removes duplicate rows.
- `drop_duplicates(subset=[])` – Identifies duplicates based on selected columns.
- `inplace=True` – Applies modifications directly to the original DataFrame.

### 5. Data Reshaping

**pivot()**
- Reshapes data by converting unique row and column combinations into a tabular format.
- Does not support aggregation.
- Raises an error when duplicate index-column combinations exist.

**pivot_table()**
- Reshapes data and supports aggregation.
- Handles duplicate combinations using aggregation functions.
- Supports functions such as `sum`, `mean`, `count`, `min`, and `max`.

## Tools & Libraries Used

- Python
- Pandas
- NumPy
- Jupyter Notebook

## Key Learnings

- Identifying and counting missing values in datasets.
- Handling missing data using different techniques.
- Replacing missing values with suitable alternatives.
- Understanding forward fill and backward fill.
- Removing duplicate records from datasets.
- Understanding the use of `inplace=True`.
- Converting data types using `astype()`.
- Understanding the differences between `pivot()` and `pivot_table()`.

## Conclusion

Practiced essential Pandas data-cleaning and data-reshaping techniques that help improve data quality and prepare datasets for effective data analysis.

**Day 29 completed – Continuing my Python Learning Journey!**
