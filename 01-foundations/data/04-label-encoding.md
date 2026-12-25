# Label Encoding

Converts categorical text labels into integers so machine learning algorithms can process them.

```python
from sklearn.preprocessing import LabelEncoder

encoder = LabelEncoder()
labels = encoder.fit_transform(df["column"])
```
