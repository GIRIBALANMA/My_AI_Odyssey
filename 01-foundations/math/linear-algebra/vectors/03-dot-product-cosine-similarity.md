# Linear Algebra: Dot Product & Cosine Similarity

## Core Formula

$$\vec{A} \cdot \vec{B} = \|\vec{A}\|\|\vec{B}\| \cos\theta$$

When $\theta$ is given for 2D vectors $A = (x_1, x_2)$ and $B = (y_1, y_2)$:

$$\vec{A} \cdot \vec{B} = \|\vec{A}\|\|\vec{B}\| \cos\theta = \left(\sqrt{x_1^2 + x_2^2}\right) \cdot \left(\sqrt{y_1^2 + y_2^2}\right) \cdot \cos\theta$$

---

## Intuition

- **Dot Product** measures **Direction + Size** — it answers: *"How similar are they, and how big are they?"*
- **Cosine Similarity** measures **Direction only** — it answers: *"Do they point the same way, ignoring size?"*

### Quick Memory Trick

$$\text{Dot Product} = \text{Similarity} \times \text{Size}$$

$$\text{Cosine Similarity} = \frac{\text{Dot Product}}{\text{Size}} \quad \text{(cancels out sizes, leaving pure similarity)}$$

---

## Dot Product vs. Cosine Similarity

| Feature | Dot Product | Cosine Similarity |
| :--- | :--- | :--- |
| **Formula** | $\vec{A} \cdot \vec{B} = \lVert\vec{A}\rVert\lVert\vec{B}\rVert \cos\theta$ | $\cos\theta = \dfrac{\vec{A} \cdot \vec{B}}{\lVert\vec{A}\rVert\lVert\vec{B}\rVert}$ |
| **Sensitivity to Length** | Yes — longer vectors give bigger scores | No — length is divided out |
| **Output Range** | $(-\infty, \infty)$ | $[-1, 1]$ |
| **When to Use** | Where weights matter (e.g., Neural Networks) | Where pure similarity matters (e.g., text/embeddings) |

---

## Similarity Measures by Angle ($\theta$)

| Angle ($\theta$) | $\cos\theta$ | Decimal | Meaning |
| :--- | :--- | :--- | :--- |
| $0^\circ$ | $\cos(0^\circ) = 1$ | $1.0$ | Exact same direction **(Max Similarity)** |
| $45^\circ$ | $\cos(45^\circ) = \frac{1}{\sqrt{2}}$ | $0.71$ | Pointing in the same general direction |
| $90^\circ$ | $\cos(90^\circ) = 0$ | $0.0$ | Perpendicular / Orthogonal / Completely unrelated |
| $180^\circ$ | $\cos(180^\circ) = -1$ | $-1.0$ | Exact opposite direction **(Max Dissimilarity)** |

![Dot Product and Cosine Similarity Diagram](diagrams/dot-product-cosine-similarity.svg)

---

## Python (NumPy) Quick Reference

```python
import numpy as np

def cosine_similarity(u, v):
    return np.dot(u, v) / (np.linalg.norm(u) * np.linalg.norm(v))

a = np.array([2, 3])
b = np.array([4, 1])

print("Dot Product:", np.dot(a, b))
print(f"Cosine Similarity: {cosine_similarity(a, b):.4f}")

# Key angle benchmarks
v_same = np.array([4, 6])      # 0°   -> 1.0
v_orth = np.array([-3, 2])     # 90°  -> 0.0
v_opp  = np.array([-2, -3])    # 180° -> -1.0

print("0° (same):      ", cosine_similarity(a, v_same))
print("90° (orthogonal):", cosine_similarity(a, v_orth))
print("180° (opposite):", cosine_similarity(a, v_opp))
```
