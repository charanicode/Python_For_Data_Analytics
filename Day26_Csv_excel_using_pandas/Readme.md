# Day 26 – Working with CSV and Excel Files Using Pandas

## 📌 Overview
In Day 26 of my Python Learning Journey, I practised working with CSV and Excel files using **Pandas**. I explored how to import data, select specific columns, read limited rows, customize separators, and export DataFrames into Excel files.

## 📚 Topics Covered

### 1. Reading CSV Files
- Reading CSV files using `pd.read_csv()`.
- Selecting specific columns using `usecols`.
- Setting a column as the index using `index_col`.
- Reading a limited number of rows using `nrows`.
- Handling different delimiters using `sep`.

### 2. Installing OpenPyXL
Installed the OpenPyXL library to support Excel file operations.

```bash
python -m pip install openpyxl
```

### 3. Exporting DataFrames to Excel
- Creating DataFrames using Pandas.
- Exporting DataFrames using `to_excel()`.
- Saving Excel files without index columns using `index=False`.

### 4. Reading Excel Files
Practised reading Excel files using `pd.read_excel()`.

- Reading complete Excel datasets.
- Selecting specific columns using `usecols`.
- Reading limited rows using `nrows`.

### 5. Working with Multiple Excel Sheets
- Creating Excel files with multiple worksheets.
- Using `pd.ExcelWriter()`.
- Writing different DataFrames into separate sheets.
- Naming worksheets using `sheet_name`.

## 💻 Libraries Used

- **Pandas** – Data manipulation and analysis.
- **OpenPyXL** – Excel file reading and writing support.

## 🛠️ Tools Used
- Python
- Jupyter Notebook
- VS Code
- GitHub

## 🎯 Key Learning Outcomes

By completing Day 26, I learned how to:

- Import datasets from CSV and Excel files.
- Extract specific columns and rows.
- Work with different CSV delimiters.
- Export Pandas DataFrames into Excel files.
- Create Excel workbooks with multiple sheets.
- Handle structured data using Pandas.

## 📂 Files
- `day26_pandas_excel_csvfiles.ipynb` – Jupyter Notebook containing practical examples.

## 🚀 Learning Journey
This practice is part of my continuous Python Learning Journey, focused on developing practical data analysis skills using Python and Pandas.

**Next Step:** Continue exploring Pandas for data cleaning, manipulation, and analysis.

---

⭐ If you find this repository useful, feel free to explore my learning journey!
