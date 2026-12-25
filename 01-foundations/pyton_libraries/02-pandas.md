# Pandas

Pandas is used for data processing and data analysis.

## Installation & Importing

- **Terminal:** `pip install pandas`
- **Google Colab:** `!pip install pandas`

```python
import pandas as pd
```

## DataFrame (`df`)

A **DataFrame** is a 2D tabular data structure with labeled axes (rows and columns).

### Creating & Exporting DataFrames

```python
# 1. From dataset/array data
df = pd.DataFrame(boston_dataset.data, columns=[...])

# 2. From a CSV file
df = pd.read_csv("file_path.csv")

# 3. From an Excel file
df = pd.read_excel("file_path.xlsx")

# 4. Exporting a DataFrame to CSV
df.to_csv("output_file_name.csv")
```

## DataFrame Inspection

| Method / Attribute | Description |
| :--- | :--- |
| `df.shape` | Returns `(rows, cols)`, e.g., `(100, 15)` |
| `df.head()` | Outputs the first 5 rows with column labels |
| `df.tail()` | Outputs the last 5 rows with column labels |
| `df.info()` | Description of the table, column types, and structure |

## Missing Values & Value Counts

```python
# Check if values are null
df.isnull()

# Count missing values per column
df.isnull().sum()

# Count occurrences of unique values in a column
df.value_counts("Outcome")
# Example output:
# Outcome
# Pass    905
# Fail     95
```

## GroupBy & Statistical Measures

```python
# Group by a column and compute mean
df.groupby("Outcome").mean()
```

| Method | Description |
| :--- | :--- |
| `df.count()` | Number of non-null values in each column |
| `df.mean()` | Mean value of each column |
| `df.std()` | Standard deviation of each column |
| `df.min()` | Minimum value of each column |
| `df.max()` | Maximum value of each column |
| `df.describe()` | All summary statistics at once (`count`, `mean`, `std`, `min`, `25%`, `50%`, `75%`, `max`) |

## DataFrame Manipulation

### Adding a Column

```python
df["NewColumn"] = new_column

# Example
df["Price"] = df["Price"] - df["Discount"]
```

### Deleting a Row or Column

```python
# Index-based drop (axis=0 for row, axis=1 for column)
df.drop(index=0, axis=0)   # Deletes 0th row
df.drop(index=0, axis=1)   # Deletes 0th column (when index is column label)

# Delete an entire column by name
df.drop(columns="Name", axis=1)
```

### Locating Rows & Columns with `iloc`

Syntax: `df.iloc[row_start:row_end, col_start:col_end]`

```python
df.iloc[0]          # Prints all values of row 0
df.iloc[:, 0]       # Prints all values of column 0
df.iloc[5:10, 2:3]  # Prints values of column 2 for rows 5 to 9
```
