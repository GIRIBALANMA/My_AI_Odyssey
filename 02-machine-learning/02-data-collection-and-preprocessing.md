# Data Collection & Preprocessing

## Where to Collect Data

1. Kaggle
2. UCI Machine Learning Repository
3. Google Dataset Search
4. GitHub & Hugging Face

### Using the Kaggle API (in Google Colab)

Instead of downloading large datasets locally and uploading them to Colab, use the Kaggle API:

- **Install:** `pip install kaggle`
- **Import:** `import kaggle as kg`
- **Authentication:** Log in to Kaggle -> Go to **Profile** -> Create API key -> Download `kaggle.json`.

---

## Handling Missing Values

No real-world dataset is complete (except synthetic datasets). Missing values can cause model performance degradation.

### Types of Missing Values

1. **MCAR (Missing Completely at Random):** Missingness has no relationship with any other data *(safe to drop)*.
2. **MAR (Missing at Random):** Missingness depends on other observed columns.
3. **MNAR (Missing Not at Random):** Missingness depends on the missing value itself.

### Approaches to Handle Missing Values

1. **Imputation:** Filling missing data using mathematical approaches.
2. **Dropping:** Deleting rows/columns directly only when necessary.

---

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

---

## Data Standardisation (Z-Score)

A preprocessing technique that rescales features so large ranges do not dominate variables with small ranges. After standardisation, values have a **mean of 0** and a **standard deviation of 1**.

$$z = \frac{x - \mu}{\sigma}$$

Where $\mu$ is the mean and $\sigma$ is the standard deviation.

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
new_col = scaler.fit_transform(df[["column"]])
```

---

## Label Encoding

Converts categorical text labels into integers so machine learning algorithms can process them.

```python
from sklearn.preprocessing import LabelEncoder

encoder = LabelEncoder()
labels = encoder.fit_transform(df["column"])
```

---

## Data Splitting: Train & Test

A model should perform well on unseen data. Directly evaluating on real-world unseen data without prior testing is risky, so we split the dataset into training and testing sets and use the test split as unseen data.

```mermaid
flowchart TB
    D["Dataset (100%)"] --> Tr["Training Set (80%)"]
    D --> Te["Testing Set (20%)"]
```

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, Y, test_size=0.2, random_state=42)
```

- **`test_size=0.2`:** Partitions 20% of the data for testing and the remaining 80% for training the model.
- **`random_state=42`:** A seed number used to control the pseudo-random number generator. This arbitrary number ensures that the random shuffling always produces the exact same order whenever and wherever the program is executed (fixed and consistent randomness).
