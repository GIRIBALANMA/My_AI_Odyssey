# Handling Imbalanced Data

## What is Data Imbalance?

**Data imbalance** happens when one category (**the majority class**) makes up most of a dataset, while another category (**the minority class**) appears very rarely.

### Example: Credit Card Transactions

In a bank dataset of **10,000** credit card transactions:

- **9,900 transactions (99%)** are normal (**Majority Class**)
- **100 transactions (1%)** are fraud (**Minority Class**)

---

## Best Approach: Undersampling

**Undersampling** shrinks the majority class in your dataset so it is closer in size to the minority class, giving your model a more balanced training set.

### Visual Comparison: Before vs. After Undersampling

```mermaid
xychart-beta
    title "Before Undersampling (Imbalanced)"
    x-axis ["Class A (Majority)", "Class B (Minority)"]
    y-axis "Samples" 0 --> 100
    bar [95, 15]
```

```mermaid
flowchart LR
    A["Imbalanced Dataset<br/>Class A (Majority) >> Class B (Minority)"] -->|Undersampling| B["Balanced Dataset<br/>Class A ≈ Class B"]
```

```mermaid
xychart-beta
    title "After Undersampling (Balanced)"
    x-axis ["Class A", "Class B"]
    y-axis "Samples" 0 --> 100
    bar [15, 15]
```

---

## Python Implementation

```python
import pandas as pd

# Suppose df has a 'Class' column where 0 = normal (9900) and 1 = fraud (100)
majority = df[df["Class"] == 0]
minority = df[df["Class"] == 1]

# Undersample majority class to match minority count
majority_downsampled = majority.sample(n=len(minority), random_state=42)

# Combine into a balanced dataset
df_balanced = pd.concat([majority_downsampled, minority]).sample(frac=1, random_state=42)
print(df_balanced["Class"].value_counts())
```
