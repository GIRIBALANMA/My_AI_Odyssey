# Feature Extraction & TF-IDF

## What is Feature Extraction?

**Feature extraction** creates new, more informative features from raw data—either by summarizing or transforming existing columns (domain features, dates, aggregations) or by projecting high-dimensional data into fewer components (PCA, TF-IDF, embeddings).

### Types of Feature Extraction
- **Domain / Math Ratios**
- **Datetime Parts**
- **Group Aggregations**
- **Dimensionality Reduction**
- **Text / NLP**
- **Images / Audio**

---

## TF-IDF (Term Frequency–Inverse Document Frequency)

**TF-IDF** is a text-weighting technique that turns words into numbers based on how important a word is to one document relative to a whole collection of documents.

### Notation
- $t$: A term (word) in a document
- $n(t)$: Total count of term $t$ in the document (or documents containing $t$ for IDF)
- $d$: A document containing $N$ terms/words
- $N(d)$: Total count of all terms in the document (or total documents in the collection for IDF)

### How the Two Halves Work

1. **TF (Term Frequency):** How often a word appears inside a single document.

$$\text{TF}(t, d) = \frac{n(t)}{N(d)}$$

- *Intuition:* If `"refund"` appears 4 times in one ticket, it is probably central to that ticket.

2. **IDF (Inverse Document Frequency):** How rare that word is across all documents.

$$\text{IDF}(t) = \log\left(\frac{N(d)}{n(t)}\right)$$

- *Intuition:* If `"the"` appears in 99% of tickets, its IDF is tiny; if `"chargeback"` appears in 2% of tickets, its IDF is high.

### Combined Score

$$\text{TF-IDF}(t, d) = \text{TF}(t, d) \times \text{IDF}(t)$$

![TF-IDF Visualization](diagrams/tfidf-visualization.svg)

---

## Python Implementation (`TfidfVectorizer`)

```python
from sklearn.feature_extraction.text import TfidfVectorizer

docs = [
    "Customer requested a refund for the duplicate charge",
    "The chargeback was filed after the refund failed",
    "The order was delivered on time",
]

vectorizer = TfidfVectorizer()
X = vectorizer.fit_transform(docs)

print("Vocabulary:", vectorizer.get_feature_names_out())
print("TF-IDF Matrix:\n", X.toarray().round(2))
```
