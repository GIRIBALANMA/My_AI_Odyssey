# Handling Missing Values

No real-world dataset is complete (except synthetic datasets). Missing values can cause model performance degradation.

## Types of Missing Values

1. **MCAR (Missing Completely at Random):** Missingness has no relationship with any other data *(safe to drop)*.
2. **MAR (Missing at Random):** Missingness depends on other observed columns.
3. **MNAR (Missing Not at Random):** Missingness depends on the missing value itself.

## Approaches to Handle Missing Values

1. **Imputation:** Filling missing data using mathematical approaches.
2. **Dropping:** Deleting rows/columns directly only when necessary.

## Imputation (3M: Mean, Median, Mode)

1. **Mean:** Best for numerical data with a normal distribution *(without outliers)*.
2. **Median:** Best for skewed numerical data *(even with outliers)*.
3. **Mode:** Best for categorical data.

### Step 1: Find Missing-Valued Columns

```python
df = pd.read_csv("...")
df.isnull().sum()  # or df.isna().sum()
```

### Step 2: Compute & Fill with 3M

```python
mean = df["Target"].mean()
median = df["Target"].median()
mode = df["Target"].mode()[0]

# Assign to a new column
df["new_col"] = df["Target"].fillna(mean)

# Or update in place
df["Target"].fillna(df["Target"].mean(), inplace=True)
```

## Dropping Missing Values

```python
df_clean = df.dropna()             # Drop row if it has at least one NaN
df_clean = df.dropna(how="all")    # Drop row only if all values are NaN
df_clean = df.dropna(axis=1)       # Drop columns that have at least one NaN
```
