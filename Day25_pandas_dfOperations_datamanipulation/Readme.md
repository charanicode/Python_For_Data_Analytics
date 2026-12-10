# Day-25 Pandas DataFrame Operations & Data Manipulation

## 📚 Topics Covered Today

Today, I practiced Pandas DataFrame operations and learned how to group data, filter records, update values, delete rows and columns, identify duplicates, and export data into CSV files.

### 1. GroupBy Operations
- Used `groupby()` to group data based on company names.
- Calculated the total salary for each company using `sum()`.
- Calculated average salary based on age using `mean()`.
- Used `reset_index()` to convert grouped results into a DataFrame.

### 2. String Operations
- Filtered names starting with specific characters using `str.startswith()`.
- Filtered names containing a particular character using `str.contains()`.
- Filtered names ending with a specific character using `str.endswith()`.
- Converted string values into uppercase using `str.upper()`.
- Converted string values into lowercase using `str.lower()`.

### 3. Updating DataFrame Values
- Updated specific employee details using `loc[]`.
- Modified individual column values based on conditions.
- Increased all employee ages using column operations.
- Updated multiple columns such as Company and Salary for a particular employee.

### 4. Deleting Rows and Columns
- Removed a column using `drop(columns=...)`.
- Deleted rows based on specific conditions using `drop()`.
- Filtered records using comparison operators.
- Removed multiple employees using `isin()` with the NOT operator (`~`).

### 5. CSV File Operations
- Exported DataFrame data into a CSV file using `to_csv()`.
- Used `index=False` to avoid exporting the DataFrame index.

### 6. Duplicate and Unique Value Operations
- Practiced removing duplicate records using `drop_duplicates()`.
- Retrieved unique values from a column using `unique()`.
- Counted distinct values using `nunique()`.

## 🛠️ Tools & Technologies Used

- Python
- Pandas
- Jupyter Notebook

## 🎯 Learning Outcome

- Improved understanding of Pandas DataFrame manipulation.
- Learned grouping and aggregation operations.
- Practiced filtering data using string methods and conditions.
- Gained experience in updating and deleting DataFrame records.
- Learned how to identify duplicates and unique values.
- Practiced exporting DataFrame data into CSV files.

**Day 25 completed – Continuing my Python Data Analytics learning journey!** 🚀
