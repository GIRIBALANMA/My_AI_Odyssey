# Data Collection

## Where to Collect Data

1. Kaggle
2. UCI Machine Learning Repository
3. Google Dataset Search
4. GitHub & Hugging Face

## Using the Kaggle API (in Google Colab)

Instead of downloading large datasets locally and uploading them to Colab, use the Kaggle API:

- **Install:** `pip install kaggle`
- **Import:** `import kaggle as kg`
- **Authentication:** Log in to Kaggle -> Go to **Profile** -> Create API key -> Download `kaggle.json`.

### Python Example (Colab / Local)

```python
import os
import zipfile
import pandas as pd

# 1. Configure Kaggle credentials (after uploading kaggle.json)
os.makedirs(os.path.expanduser("~/.kaggle"), exist_ok=True)
# !cp kaggle.json ~/.kaggle/ && chmod 600 ~/.kaggle/kaggle.json

# 2. Download & unzip a dataset via Kaggle API
# !kaggle datasets download -d uciml/iris
with zipfile.ZipFile("iris.zip", "r") as z:
    z.extractall("data")

# 3. Load into Pandas
df = pd.read_csv("data/Iris.csv")
print(df.head())
```
