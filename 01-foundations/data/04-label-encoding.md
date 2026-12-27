# Label Encoding

Converts categorical text labels into integers so machine learning algorithms can process them.

![Label Encoding Diagram](diagrams/label-encoding.svg)

```python
from sklearn.preprocessing import LabelEncoder

encoder = LabelEncoder()
labels = encoder.fit_transform(df["column"])
```
