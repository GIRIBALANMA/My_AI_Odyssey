# Data Splitting: Train & Test

A model should perform well on unseen data. Directly evaluating on real-world unseen data without prior testing is risky, so we split the dataset into training and testing sets and use the test split as unseen data.

![Train and Test Split Diagram](diagrams/train-test-split.svg)

```python
from sklearn.model_selection import train_test_split

X_train, X_test, y_train, y_test = train_test_split(X, Y, test_size=0.2, random_state=42)
```

- **`test_size=0.2`:** Partitions 20% of the data for testing and the remaining 80% for training the model.
- **`random_state=42`:** A seed number used to control the pseudo-random number generator. This arbitrary number ensures that the random shuffling always produces the exact same order whenever and wherever the program is executed (fixed and consistent randomness).
