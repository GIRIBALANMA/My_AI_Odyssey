# Types of Machine Learning

Machine learning learns from data without explicit programming.

- **What is Supervision?** An act of guiding, overseeing, and directing work or an activity to make sure tasks are done safely, accurately, and effectively.

## Three Main Types

1. **Supervised Learning**
2. **Unsupervised Learning**
3. **Reinforcement Learning**

---

## 1. Supervised Learning

An ML algorithm that learns from **labeled data**, where the dataset contains **input-output pairs** (a supervisor for the model). The model tries to find the relationship/pattern between input and output.

```mermaid
flowchart LR
    S["Squares (labeled)"] --> M["ML Model"]
    C["Circles (labeled)"] --> M
    U["Oval (unknown input)"] --> M
    M -->|Predicts| O["'Circle'"]
```

### Types of Supervised Learning

1. **Classification:** Predicting a class or discrete value.
   - *Examples:* Male/Female, True/False, Cat/Dog.
2. **Regression:** Predicting a quantity or continuous value.
   - *Examples:* Salary, Price, Ratings.

---

## 2. Unsupervised Learning

An ML algorithm that learns from **unlabeled data**, where no output labels are provided beforehand.

```mermaid
flowchart LR
    A["Unlabeled Data<br/>(Mixed Squares & Circles)"] --> B["ML Model<br/>(Sees patterns)"]
    B --> C["Class 1: Squares"]
    B --> D["Class 2: Circles"]
```

### Types of Unsupervised Learning

1. **Clustering:** Grouping similar data points together.
   - *Example:* Grouping students based on scores.
2. **Association:** Finding relationships between data points themselves.
   - *Example:* A person buying a laptop tends to buy a bag.

---

## 3. Reinforcement Learning

An area of machine learning concerned with how an intelligent agent takes actions in an environment to maximize its rewards.

### Key Components
1. **Environment**
2. **Agent**
3. **Action**
4. **Reward**

```mermaid
flowchart LR
    Agent -->|Action| Environment
    Environment -->|State & Reward| Agent
```

---

## Python Quick Examples (`scikit-learn`)

```python
import numpy as np
from sklearn.linear_model import LinearRegression, LogisticRegression
from sklearn.cluster import KMeans

# 1. Supervised — Regression (predict continuous value)
X = np.array([[1], [2], [3], [4]])
y_reg = np.array([2, 4, 6, 8])
reg = LinearRegression().fit(X, y_reg)
print("Regression prediction for 5:", reg.predict([[5]])[0])

# 2. Supervised — Classification (predict class label)
y_cls = np.array([0, 0, 1, 1])
clf = LogisticRegression().fit(X, y_cls)
print("Classification prediction for 3.5:", clf.predict([[3.5]])[0])

# 3. Unsupervised — Clustering (no labels needed)
kmeans = KMeans(n_clusters=2, n_init="auto", random_state=42).fit(X)
print("Cluster assignments:", kmeans.labels_)
```
