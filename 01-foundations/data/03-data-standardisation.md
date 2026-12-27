# Data Standardisation (Z-Score)

A preprocessing technique that rescales features so large ranges do not dominate variables with small ranges. After standardisation, values have a **mean of 0** and a **standard deviation of 1**.

$$z = \frac{x - \mu}{\sigma}$$

Where $\mu$ is the mean and $\sigma$ is the standard deviation.

![Data Standardisation Z-Score Diagram](diagrams/data-standardisation.svg)

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
new_col = scaler.fit_transform(df[["column"]])
```
